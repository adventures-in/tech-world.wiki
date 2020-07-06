Working on: [i3: Add sign in with github + firebase auth by nickmeinhold · Pull Request #32 · Adventures-In/Tech-World](https://github.com/Adventures-In/Tech-World/pull/32)

[GitHub OAuth application settings](https://github.com/organizations/Adventures-In/settings/applications/1327180)

There are some powerful options for configuring hosting:
- [Configure hosting behavior  |  Firebase](https://firebase.google.com/docs/hosting/full-config)
- Specifically, we can:
  - Direct hosting requests to a cloud function: [Serve dynamic content and host microservices with Cloud Functions](https://firebase.google.com/docs/hosting/functions#direct_requests_to_function)

What about dynamic links? 
- [Set up a custom domain for Dynamic Links  |  Firebase](https://firebase.google.com/docs/dynamic-links/custom-domains#priority_order)


A `StoreConnector` at the top of the widget tree rebuilds based on `AppState.authState`, and either `HomePage` or `AuthPage` is built.  The initial state is `AuthState.checking` so `AuthPage` is always built first. 

Two things happen (conceptually) in parallel:
- `DealWithAuthCode` is dispatched when the app loads 
- `CheckAuthState` is dispatched when `AuthPage` 

#### DealWithAuthCode 

- if a `code` is present, call `AuthService.exchangeCodeForToken()` which returns a `StoreAuthToken` 

#### CheckAuthState 

- 

