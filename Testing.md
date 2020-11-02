### Integration tests (WIP) 
1. install [redux-devtools-cli](https://github.com/reduxjs/redux-devtools/tree/master/packages/redux-devtools-cli)
   - `npm install -g redux-devtools-cli`
1. run redux devtools
   - `redux-devtools --open`
1. setup chrome driver 
   - [An introduction to integration testing > Flutter Web](https://flutter.dev/docs/cookbook/testing/integration/introduction#6b-web)
1. run chrome driver 
   - `~/utils/chromedriver --port=4444`
1. run the integration tests 
   - `flutter drive --target=test_driver/app.dart --browser-name=chrome --release -d chrome`


## Integration Tests 

### Web Integration Tests 

See: [An introduction to integration testing - Flutter > web](https://flutter.dev/docs/cookbook/testing/integration/introduction#6b-web)

#### Chrome 
- download the correct driver as per flutter docs above 
- chromedriver --port=4444
- run the integration test with: flutter drive --target=test_driver/app.dart --browser-name=chrome --release -d chrome 
- a chrome window opens and immediately closes but command line output shows tests apparently run through as normal 

#### Safari 
See: [Testing with WebDriver in Safari | Apple Developer Documentation](https://developer.apple.com/documentation/webkit/testing_with_webdriver_in_safari)  
- driver is already installed on macOS 
- Allow Remote Automation 
  - see: ['Allow Remote Automation' option error in Safari driver · Issue #61971 · flutter/flutter](https://github.com/flutter/flutter/issues/61971) 
- run driver with safaridriver --port=4444
- run the integration test with: flutter drive --target=test_driver/app.dart --browser-name=safari --release -d web-server 
  - the device is set as ‘web-server’ (not mentioned in flutter docs but seems to work) 
