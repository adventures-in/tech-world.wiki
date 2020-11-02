## Get the project 

1. clone the project into 'tech_world', or anything with lowercase and underscores (restriction of dart packages)

## Setup the environment 

1. enable flutter web if not already done (see [Building a web application with Flutter - Flutter](https://flutter.dev/docs/get-started/web))

## Firebase config 
### (if you want to join as a collaborator)

1. ask an admin to be [added](https://support.google.com/firebase/answer/7000272?hl=en) to the [firebase project](https://console.firebase.google.com/project/adventures-in-tech-world)
1. setup [firebase cli](https://firebase.google.com/docs/cli), if not done already
1. install `gsutil` 
1. get the missing credential files - run: `./get-credentials.sh`

### (if you don't want to join as a collaborator)
1. create a firebase project, see: [Add Firebase to your JavaScript project](https://firebase.google.com/docs/web/setup)
1. run `firebase init` and follow the prompts 
1. add firebase config to `index.html`
   1. see [Add Firebase to your JavaScript project > Add SDKs](https://firebase.google.com/docs/web/setup#add-sdks-initialize)
   1. use the "From the CDN" method for local debugging 

