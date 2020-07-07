Working on: [i3: Add sign in with github + firebase auth by nickmeinhold · Pull Request #32 · Adventures-In/Tech-World](https://github.com/Adventures-In/Tech-World/pull/32)

Common destinations: 
- https://adventures-in-tech-world.web.app/#/
- [GitHub OAuth application settings](https://github.com/organizations/Adventures-In/settings/applications/1327180)
- [adventures-in-tech-world > cloud functions – Firebase console](https://console.firebase.google.com/project/adventures-in-tech-world/functions/logs?search=&severity=DEBUG&)

There are some powerful options for configuring hosting:
- [Configure hosting behavior  |  Firebase](https://firebase.google.com/docs/hosting/full-config)
- Specifically, we can:
  - Direct hosting requests to a cloud function: [Serve dynamic content and host microservices with Cloud Functions](https://firebase.google.com/docs/hosting/functions#direct_requests_to_function)

What about dynamic links? 
- [Set up a custom domain for Dynamic Links  |  Firebase](https://firebase.google.com/docs/dynamic-links/custom-domains#priority_order)
- [Dynamic Links in Flutter a Complete guide - FilledStacks](https://www.filledstacks.com/post/dynamic-links-in-flutter-a-complete-guide/)

We can set the headers, but probably not with a parsed variable:
- [Configure hosting behavior  |  Firebase > Headers](https://firebase.google.com/docs/hosting/full-config#headers)

We can send data through the github auth sequence using `state`
- [Authorizing OAuth Apps | GitHub Developer Guide](https://developer.github.com/apps/building-oauth-apps/authorizing-oauth-apps/) 

Can we use the Firebase JS SDK? (doesn't appear to be available for the Flutter plugin, could we write a plugin?) 
- [Authenticate Using GitHub with JavaScript  |  Firebase](https://firebase.google.com/docs/auth/web/github-auth) 
- [How to Write a Flutter Web Plugin - Flutter - Medium](https://medium.com/flutter/how-to-write-a-flutter-web-plugin-5e26c689ea1) 

We can require authorization in the cloud function: 
- https://stackoverflow.com/a/42752550/1992736 
- [functions-samples/authorized-https-endpoint at master · firebase/functions-samples](https://github.com/firebase/functions-samples/tree/master/authorized-https-endpoint) 

We can configure hosting to redirect to a cloud function: 
- https://firebase.google.com/docs/hosting/full-config#direct_requests_to_a_function 

Resources: 
- [Advance Url Navigation for Flutter Web - Flutter Community - Medium](https://medium.com/flutter-community/advance-url-navigation-for-flutter-web-d8b5f2d424e6)
- [onGenerateRoute property - MaterialApp class - material library - Dart API](https://api.flutter.dev/flutter/material/MaterialApp/onGenerateRoute.html)
- [Flutter - Flutter Web - 404 - Direct URL - No Hash](https://www.didierboelens.com/2020/02/flutter-web-404-direct-url-no-hash/)
- [Pass arguments to a named route - Flutter](https://flutter.dev/docs/cookbook/navigation/navigate-with-arguments)
- [dart - Navigate to a webpage directly with url parameters in flutter web - Stack Overflow](https://stackoverflow.com/questions/60583232/navigate-to-a-webpage-directly-with-url-parameters-in-flutter-web)
- [HTTP Functions  |  Cloud Functions Documentation  |  Google Cloud](https://cloud.google.com/functions/docs/writing/http)
- [Get Query Strings and Parameters in Express.js](https://stackabuse.com/get-query-strings-and-parameters-in-express-js/)
- [Implementing Firebase GitHub Authentication in Flutter](https://medium.com/flutter-community/implementing-firebase-github-authentication-in-flutter-1c49a172c648)

A `StoreConnector` at the top of the widget tree rebuilds based on `AppState.authState`, and either `HomePage` or `AuthPage` is built.  The initial state is `AuthState.checking` so `AuthPage` is always built first. 

Two things happen (conceptually) in parallel:
- `DealWithAuthCode` is dispatched when the app loads 
- `CheckAuthState` is dispatched when `AuthPage` 

#### DealWithAuthCode 

- if a `code` is present, call `AuthService.exchangeCodeForToken()` which returns a `StoreAuthToken` 

#### CheckAuthState 

- 

