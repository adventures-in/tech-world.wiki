
## Common Destinations
- https://adventures-in-tech-world.web.app/#/
- [GitHub OAuth application settings](https://github.com/organizations/Adventures-In/settings/applications/1327180)
- [adventures-in-tech-world > cloud functions – Firebase console](https://console.firebase.google.com/project/adventures-in-tech-world/functions/logs?search=&severity=DEBUG&)

## Auth Providers 

### GitHub 

#### [Identifying and authorizing users for GitHub Apps](https://developer.github.com/apps/building-github-apps/identifying-and-authorizing-users-for-github-apps/)

#### Other Documentation 

- [Developers - GitHub Docs](https://docs.github.com/en/developers)
- [GitHub OAuth application settings](https://github.com/organizations/Adventures-In/settings/applications/1327180)
- [GitHub GraphQL API - GitHub Docs](https://docs.github.com/en/graphql) 
- [Using the Explorer | GitHub Developer Guide](https://developer.github.com/v4/guides/using-the-explorer/) 

#### Example Apps 

- [Write a Flutter desktop application](https://codelabs.developers.google.com/codelabs/flutter-github-graphql-client/#6)

#### GraphQL Client 
- using: [gql-dart/gql](https://github.com/gql-dart/gql)
- worth a look: [graphql_flutter](https://github.com/zino-app/graphql-flutter/tree/master/packages/graphql_flutter) (uses [gql-dart/gql](https://github.com/gql-dart/gql))

## Firebase Auth 

### Errors 

As described in [[FIREBASE_AUTH] Consider strongly typing exceptions and/or returning results with errors · Issue #2653 · FirebaseExtended/flutterfire](https://github.com/FirebaseExtended/flutterfire/issues/2653) there are plans to change from using `PlatformException`s with `String`s to specifically typed `Exception`s or an `error` member of `AuthResult`. 

#### Handling account-exists-with-different-credential Errors
- [Authenticate Using GitHub with JavaScript  |  Firebase > Handling account-exists-with-different-credential Errors](https://firebase.google.com/docs/auth/web/github-auth#expandable-1)

### Auth State 
#### Anonymous Sign In 

[UserRecord is missing isAnonymous · Issue #127 · firebase/firebase-admin-node](https://github.com/firebase/firebase-admin-node/issues/127)

#### onAuthStateChanged 

[Auth | JavaScript SDK  |  Firebase > onAuthStateChanged](https://firebase.google.com/docs/reference/js/firebase.auth.Auth#onauthstatechanged)
- the observer is only triggered on sign-in or sign-out 
- null indicates user not signed in

## App Auth Flow

Initial State:
- `step` => `checking` 
- `userData` => null 

### Auth Steps 
#### checking 
- the inital step 

#### signingInAnonymously 
- 

#### checkingForGitHubToken
- 

#### waitingForInput
- 

#### requestingGitHubAuth
- 

#### exchangingCode
- 

#### exchangedCode
- 

#### linkingGitHub
- 

#### signingInWithFirebase
- 

1. listen to firebase auth state 

- not signed in 
  - sign in anonymously 
- signed in 
  - anonymously -> sign in with github 
  - with github -> get profile 

A `StoreConnector` at the top of the widget tree rebuilds based on `AppState.authState`, and either `HomePage` or `AuthPage` is built.  The initial state is `AuthState.unkown` so `AuthPage` is always built first. 

- `AuthPage.onInit` dispatches `CheckAuthState`

`CheckAuthState` -> `CheckAuthStateMiddleware` -> `platformService.getStoredGitHubToken()`

no token found
- store `AuthStep.signingInAnonymously`
- dispatch `SignInAnonymously`

token found
- dispatch `StoreAuthToken`
- call `authService.signInWithFirebase()`
- store `Adventurer`
- store `AuthState.signedInWithFirebase`
 

#### CheckAuthState 

- 

### Using the GitHub token 

We can use the token in a Dio Interceptor:
```Dart
_dio.interceptors.add(
  InterceptorsWrapper(onRequest: (RequestOptions options) async {
    // Do something before request is sent
    options.baseUrl = 'https://api.github.com/';
    options.headers['Authorization'] = 'token $_token';
    return options; //continue
  }),
);
```

## GitHub Auth Sequence 

### Pass the uid through the auth sequence 

We can send data through the github auth sequence using `state`
- [Authorizing OAuth Apps | GitHub Developer Guide](https://developer.github.com/apps/building-oauth-apps/authorizing-oauth-apps/) 

### Configuring Hosting to redirect to cloud function

We configure hosting to [direct incoming requests to a cloud function](https://firebase.google.com/docs/hosting/functions#direct_requests_to_function) including the `code` and `state` (which is holding the uid)

There are some powerful options for configuring hosting:
- [Configure hosting behavior  |  Firebase](https://firebase.google.com/docs/hosting/full-config)


### Other Options considered 
#### Dynamic links
- [Set up a custom domain for Dynamic Links  |  Firebase](https://firebase.google.com/docs/dynamic-links/custom-domains#priority_order)
- [Dynamic Links in Flutter a Complete guide - FilledStacks](https://www.filledstacks.com/post/dynamic-links-in-flutter-a-complete-guide/)

#### Use the Firebase JS SDK
- doesn't appear to be available for the Flutter plugin, could we write a plugin?
- [Authenticate Using GitHub with JavaScript  |  Firebase](https://firebase.google.com/docs/auth/web/github-auth) 
- [How to Write a Flutter Web Plugin - Flutter - Medium](https://medium.com/flutter/how-to-write-a-flutter-web-plugin-5e26c689ea1) 

#### Require authorization in the cloud function
- https://stackoverflow.com/a/42752550/1992736 
- [functions-samples/authorized-https-endpoint at master · firebase/functions-samples](https://github.com/firebase/functions-samples/tree/master/authorized-https-endpoint) 


## Resources: 
- [Advance Url Navigation for Flutter Web - Flutter Community - Medium](https://medium.com/flutter-community/advance-url-navigation-for-flutter-web-d8b5f2d424e6)
- [onGenerateRoute property - MaterialApp class - material library - Dart API](https://api.flutter.dev/flutter/material/MaterialApp/onGenerateRoute.html)
- [Flutter - Flutter Web - 404 - Direct URL - No Hash](https://www.didierboelens.com/2020/02/flutter-web-404-direct-url-no-hash/)
- [Pass arguments to a named route - Flutter](https://flutter.dev/docs/cookbook/navigation/navigate-with-arguments)
- [dart - Navigate to a webpage directly with url parameters in flutter web - Stack Overflow](https://stackoverflow.com/questions/60583232/navigate-to-a-webpage-directly-with-url-parameters-in-flutter-web)
- [HTTP Functions  |  Cloud Functions Documentation  |  Google Cloud](https://cloud.google.com/functions/docs/writing/http)
- [Get Query Strings and Parameters in Express.js](https://stackabuse.com/get-query-strings-and-parameters-in-express-js/)
- [Implementing Firebase GitHub Authentication in Flutter](https://medium.com/flutter-community/implementing-firebase-github-authentication-in-flutter-1c49a172c648)

