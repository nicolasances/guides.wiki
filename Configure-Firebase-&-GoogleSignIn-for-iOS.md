This guide shows how to configure **Firebase** and **Google SignIn** in a React Native Toto App.

### 1. Create an app in Firebase
Start by logging in into [Firebase Console](https://console.firebase.google.com/) and create a new app (if you don't have one already created for your app): 

![Create an app](https://github.com/nicolasances/guides/blob/master/img/react-native-guides/firebase-new-app.png)

Create the new app **for iOS**. <br/>
Now start filling the details of the app: 

![Step 1](https://github.com/nicolasances/guides/blob/master/img/react-native-guides/firebase-new-app-step1.png)

In this step, those are the important parts: 
* **Bundle ID** (ID bundle iOS): this should be the bundle ID that is configured in your Xcode. You can find it under `General > Bundle Identifier`. In this case it's *org.reactjs.native.example.TotoML*

![iOS Bundle ID](https://github.com/nicolasances/guides/blob/master/img/react-native-guides/ios-bundleid.png)
