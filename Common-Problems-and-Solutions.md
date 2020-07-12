
#### A 'bad' token will cause a hard to decipher error message

<details><summary>Stack Trace</summary>

```sh
"Error: Instance of 'HttpLinkServerException'
    at Object.throw_ [as throw] (http://localhost:49567/dart_sdk.js:4322:11)
    at link$.HttpLink.new.request$ (http://localhost:49567/packages/gql_http_link/src/link.dart.lib.js:154:21)
    at request$.next (<anonymous>)
    at _AsyncStarImpl.new.runBody (http://localhost:49567/dart_sdk.js:30074:40)
    at _RootZone.runUnary (http://localhost:49567/dart_sdk.js:37065:58)
    at _FutureListener.thenAwait.handleValue (http://localhost:49567/dart_sdk.js:32049:29)
    at handleValueCallback (http://localhost:49567/dart_sdk.js:32596:49)
    at Function._propagateToListeners (http://localhost:49567/dart_sdk.js:32634:17)
    at _Future.new.[_completeWithValue] (http://localhost:49567/dart_sdk.js:32477:23)
    at async._AsyncCallbackEntry.new.callback (http://localhost:49567/dart_sdk.js:32499:35)
    at Object._microtaskLoop (http://localhost:49567/dart_sdk.js:37326:13)
    at _startMicrotaskLoop (http://localhost:49567/dart_sdk.js:37332:13)
    at http://localhost:49567/dart_sdk.js:32851:9"
```
</details>

As soon as we switch to another token, the error disappears. We are looking into how and why we have any 'bad' tokens. 

-----------

#### Signing in creates new accounts 
- do we always get the same token from github (for a particular user)? (seems not but need to test) 
- does signing in to GitHub with different tokens for the same user create different accounts? (seems to, can we prevent this?) 

-----------

```sh
Uncaught SyntaxError: Unexpected token <
```

[dart2js - Uncaught SyntaxError: Unexpected token ) · Issue #29247 · dart-lang/sdk](https://github.com/dart-lang/sdk/issues/29247)



