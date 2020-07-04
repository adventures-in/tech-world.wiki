
A `StoreConnector` at the top of the widget tree rebuilds based on `AppState.authState`, and either `HomePage` or `AuthPage` is built.  The initial state is `AuthState.checking` so `AuthPage` is always built first. 

Two things happen (conceptually) in parallel:
- `DealWithAuthCode` is dispatched when the app loads 
- `CheckAuthState` is dispatched when `AuthPage` 

#### DealWithAuthCode 

- if a `code` is present, call `AuthService.exchangeCodeForToken()` which returns a `StoreAuthToken` 

#### CheckAuthState 

- 

