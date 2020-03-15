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

You're then going to **download the plist file** that is proposed by the Firebase app creation process: 

![Download plist](https://github.com/nicolasances/guides/blob/master/img/react-native-guides/firebase-download-plist.png)

----
### 2. Place the GoogleService info plist
You should have downloaded the `GoogleService-Info.plist` file from Firebase. 

Place that file in the `ios` folder in your React Native project. 

![Copy plist vscode](https://github.com/nicolasances/guides/blob/master/img/react-native-guides/vscode-plist.png)

Now you also need to **add the plist to Xcode**: do that by clicking `File > Add files to ...` in the menu. 

![Copy plist xcode](https://github.com/nicolasances/guides/blob/master/img/react-native-guides/xcode-plist.png)

Once that is done, you'll have to **configure the URL scheme** in Xcode. <br/>
Do that by clicking (on the project) on the **Info panel**, then **adding a URL Type** and setting the **URL Scheme** to the **REVERSED_CLIENT_ID** that you find in the GoogleService-Info.plist file: 

![Setup URL scheme in xcode](https://github.com/nicolasances/guides/blob/master/img/react-native-guides/xcode-urlscheme.png)

---- 
### 3. Change your App.js
Open your `App.js` file and add this line, using the `CLIENT_ID` that you have in the GoogleService-Info.plist file: 
```
// Client Id
const clientId = Platform.OS == 'android' ? '209706877536-2hk1e5qg3ufsk5n1ojfv21thqkm1beuq.apps.googleusercontent.com' : '209706877536-2hk1e5qg3ufsk5n1ojfv21thqkm1beuq.apps.googleusercontent.com';
```

Once that is done, you can change your App.js file to **add all the code that takes care of the authentication**: 
