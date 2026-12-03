---
sidebar_position: 2
---

# Exceções

A archbase usa uma hierarquia rasa de exceções com mensagens em pt-BR (via [i18n](../theme/i18n)).

## `ArchbaseException` (base)

```dart
abstract class ArchbaseException implements Exception {
  final String message;
  final Object? cause;
  final StackTrace? stackTrace;
}
```

Toda exceção da lib estende essa. Catch genérico funciona, mas é melhor catchar o subtipo.

## `ApiException`

Erros HTTP normalizados pelo `ArchbaseErrorInterceptor`: 4xx/5xx, timeouts, sem conexão. Lê o corpo do archbase-error-handling (`{code, message, fieldErrors, globalErrors}`) e as recusas do login (`{error, message}`).

```dart
try {
  await repo.create(payload);
} on TooManyRequestsException catch (e) {
  showError('Aguarde ${e.retryAfterSeconds ?? 0} s');
} on ApiException catch (e) {
  if (e.hasFieldErrors) {
    for (final f in e.fieldErrors) {
      showError('${f.field}: ${f.message}');   // field vem de `property`
    }
  } else {
    showError(e.message);
  }
}
```

Campos:
- `statusCode` — `int?` (null para timeouts/sem conexão)
- `message` — mensagem do backend ou, sem ela, texto localizado via `ArchbaseLocalizations.current`
- `code` — código do erro: `code` do corpo ou, nas recusas do login, `error` quando tem forma de código (ex.: `TENANT_SELECTION_REQUIRED`)
- `fieldErrors` — `List<ApiFieldError>` (`field`, `message`, `code`, `rejectedValue`)
- `globalErrors` — `List<ApiGlobalError>` (`code`, `message`)
- `responseData` — corpo bruto da resposta

`TooManyRequestsException` (429) estende `ApiException` com `retryAfterSeconds`, lido do corpo ou do header `Retry-After`. Com `ApiResponse`, os mesmos dados estão em `fieldErrors`, `globalErrors`, `code` e `retryAfterSeconds`.

## `AuthException`

Lançada pelo `ArchbaseAuthService` quando o login ou o refresh falham. Subtipos: `InvalidCredentialsException` (401), `AccountLockedException` (excesso de tentativas, com `retryAfter`), `CredentialsExpiredException`, `RefreshFailedException` e, no `ArchbaseSecurityAuthService`, `MfaRequiredException` e `TenantSelectionRequiredException` — ver [Auth](../services/auth).

```dart
try {
  await auth.login({'email': '...', 'password': '...'});
} on AuthException catch (e) {
  showError(e.message);
}
```
