---
sidebar_position: 2
---

# Auth

`ArchbaseAuthService<U extends ArchbaseUser>` é a base de autenticação: persistência de token, refresh coordenado em 401, logout e `currentUser`. Para o backend Archbase (archbase-security 4.x) a lib já traz duas implementações prontas — `ArchbaseSecurityAuthService` (login próprio) e `ArchbaseOidcAuthService` (IdP externo). Para outro backend, estenda a base.

## Com o archbase-security

```dart
final auth = ArchbaseSecurityAuthService<SimpleArchbaseUser>(
  apiClient: ArchbaseBootstrap.api,
  tokens: ArchbaseTokenHolder(ArchbaseBootstrap.storage),
  userFromJson: SimpleArchbaseUser.fromJson,
);
await auth.init();
ArchbaseBootstrap.setAuthService(auth);
```

As rotas vêm de `ArchbaseConfig` (`loginEndpoint`, `refreshEndpoint`, `logoutEndpoint`) e de `ArchbaseSecurityRoutes`, e são somadas ao `baseUrl` — se o servidor tem context path, ele vai no `baseUrl`.

| Método | Backend | Falha |
|---|---|---|
| `login({'email', 'password', 'tenantId'?, 'context'?})` | `POST /api/v1/auth/login` | 401 `InvalidCredentialsException`; 429 `AccountLockedException` (`retryAfter`); `CREDENTIALS_EXPIRED` `CredentialsExpiredException`; `MfaRequiredException`; `TenantSelectionRequiredException` |
| `verifyMfa(code)` / `cancelMfa()` | `POST /api/v1/auth/mfa/verify` | 401 `InvalidCredentialsException` (o desafio continua em `pendingMfa`) |
| `fetchTenants(email)` | `GET /api/v1/auth/tenants?email=` | 429 `AccountLockedException` |
| refresh (automático, no 401) | `POST /api/v1/auth/refresh-token` com `{token}` | sessão local derrubada |
| `logout()` | `POST /api/v1/auth/logout` — revoga access e refresh | ignorada; a sessão local cai |
| `changePassword(currentPassword:, newPassword:, confirmationPassword:)` | `PATCH /api/v1/user` | `ApiException` com a mensagem do 400 |
| `sendResetPasswordEmail(email)` | `POST /api/v1/auth/sendResetPasswordEmail/{email}` | `ApiException` |
| `resetPassword(email:, code:, newPassword:)` | `POST /api/v1/auth/resetPassword` | `ApiException`; 429 `TooManyRequestsException` |

### MFA, tenant e bloqueio

```dart
try {
  await auth.login({'email': email, 'password': senha});
} on MfaRequiredException {
  final codigo = await pedirCodigo();          // TOTP ou código de recuperação
  await auth.verifyMfa(codigo);                // abre a sessão
} on TenantSelectionRequiredException catch (e) {
  final tenant = await escolher(e.options);    // ArchbaseTenantOption: tenantId, nome, label
  await auth.login({'email': email, 'password': senha, 'tenantId': tenant.tenantId});
} on AccountLockedException catch (e) {
  mostrar('Tente de novo em ${e.retryAfter.inMinutes} min');
}
```

O desafio de MFA fica só em memória (`pendingMfa`): não é token de sessão e não vai para o armazenamento.

### Validade do token

O `expires_in` do archbase-security é um **instante em epoch-milissegundos**, não a duração em segundos do OAuth 2.0. `ArchbaseTokenSet.fromJson` decide pela magnitude: `>= 10^11` é epoch-ms, `>= 10^9` é epoch-s, menor é duração em segundos.

## IdP externo (archbase-security-oidc)

Com `archbase.security.oidc.exchange.enabled=true` no backend, `ArchbaseOidcAuthService` troca o access token do IdP (`POST /api/v1/auth/oidc/exchange`) por uma sessão local curta, **sem refresh token**. No 401, a renovação pede um token novo ao IdP e troca de novo.

A lib não traz cliente OIDC. O app implementa `ArchbaseIdpTokenProvider`:

```dart
abstract class ArchbaseIdpTokenProvider {
  Future<ArchbaseIdpTokens> signIn();    // login interativo (Authorization Code + PKCE)
  Future<ArchbaseIdpTokens?> refresh();  // token válido sem interação, ou null
}
```

Com [`flutter_appauth`](https://pub.dev/packages/flutter_appauth), `signIn` chama `authorizeAndExchangeCode` e `refresh` chama `token(TokenRequest(..., refreshToken: ...))`; o README da lib tem o exemplo completo.

```dart
final auth = ArchbaseOidcAuthService<SimpleArchbaseUser>(
  apiClient: ArchbaseBootstrap.api,
  tokens: ArchbaseTokenHolder(ArchbaseBootstrap.storage),
  userFromJson: SimpleArchbaseUser.fromJson,
  idp: MeuIdp(),
);
await auth.loginWithIdp();               // ou login({'idpToken': token})

final r = await auth.logoutWithIdp();    // logout do core + /oidc/logout com o token do IdP
// r.endSessionEndpoint e r.idToken: o app encerra a sessão no IdP (endSession do flutter_appauth)
```

O tenant sai do token do IdP; sem o claim lá, use `loginWithIdp(tenantId: ...)`.

## Outro backend

Estenda a base e implemente `performLogin` e `performRefresh`:

```dart
class MeuAuthService extends ArchbaseAuthService<SimpleArchbaseUser> {
  MeuAuthService({required super.apiClient, required super.tokens})
      : super(userFromJson: SimpleArchbaseUser.fromJson);

  @override
  Future<ArchbaseLoginResult<SimpleArchbaseUser>> performLogin(
    Map<String, dynamic> credentials,
  ) async {
    final data = (await apiClient.postJson<Map<String, dynamic>>(
      '/auth/login', credentials, (json) => json,
    )).orThrow();
    return ArchbaseLoginResult(
      tokens: ArchbaseTokenSet.fromJson(data),
      user: SimpleArchbaseUser.fromJson((data['user'] as Map).cast()),
    );
  }

  @override
  Future<ArchbaseTokenSet> performRefresh(String refreshToken) async {
    final data = (await apiClient.postJson<Map<String, dynamic>>(
      '/auth/refresh', {'refreshToken': refreshToken}, (json) => json,
    )).orThrow();
    return ArchbaseTokenSet.fromJson(data);
  }

  // O padrão chama POST ArchbaseConfig.logoutEndpoint; sobrescreva se o backend não tiver.
  @override
  Future<void> performRemoteLogout() async {}
}
```

Passe também `loginEndpoint`/`refreshEndpoint`/`logoutEndpoint` e `publicPaths` em `ArchbaseConfig` — os padrões são os do archbase-security.

## User customizado

Se o app precisa de campos além de `id`, `displayName`, `email` e `roles`, implemente `ArchbaseUser` (com `toJson`, usado para restaurar a sessão sem rede) e passe o seu `userFromJson`.

## API pública

```dart
final auth = ArchbaseBootstrap.auth;

auth.currentUser.addListener(() {
  final user = auth.currentUser.value;
  print(user == null ? 'deslogado' : 'logado como ${user.displayName}');
});
auth.onLoggedIn.listen((user) { ... });
auth.onLoggedOut.listen((_) { ... });

await auth.login({'email': 'ana@exemplo.com', 'password': '...'});
await auth.logout();
```

## `ArchbaseTokenHolder`

Persiste access token, refresh token e expiração no armazenamento seguro; o interceptor de API lê o token dali. `save` mantém o refresh anterior quando o novo vem `null`.
