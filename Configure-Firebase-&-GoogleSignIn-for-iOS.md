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
### 3. Change your App.js and add a User.js
First create a `User.js` file under the `js` folder and paste the following code: 
```
class User {
  setUserInfo(userInfo) {
    this.userInfo = userInfo;
  }
}
export default new User();
```

The, open your `App.js` file and start by adding the import of User.js: 
```
import user from './js/User';
```

Then add this line, using the `CLIENT_ID` that you have in the GoogleService-Info.plist file: 
```
// Client Id
const clientId = Platform.OS == 'android' ? '209706877536-2hk1e5qg3ufsk5n1ojfv21thqkm1beuq.apps.googleusercontent.com' : '209706877536-2hk1e5qg3ufsk5n1ojfv21thqkm1beuq.apps.googleusercontent.com';
```

Once that is done, you can change your App.js file to **add all the code that takes care of the authentication** (that is, replace the current App Component with the following component (and don't forget the StyleSheet)): 
```
export default class App extends Component {

  constructor(props) {
    super(props);

    // Instantiate the sign in utility
    this.totoSignIn = new TRC.TotoSignIn(clientId);

    // this.totoSignIn.signOut();

    // Init so that the signed in check is set as 'in progress'
    this.state = {
      isSignedIn: null,
      isLoaded: false
    }

    // Bind functions
    this.onLogin = this.onLogin.bind(this);
    this.checkLoadedState = this.checkLoadedState.bind(this);

    // Check if the user is loaded
    setTimeout(this.checkLoadedState, 100);

    // Check if the user is signed in already
    this.totoSignIn.isSignedIn().then((result) => {

      // If there is a result && the result is the user info (and not false)
      if (result != null && result != false) {
        // Update the state and set the user info
        this.setState({
          isSignedIn: true,
          result // userInfo
        }, () => {
          result().then((r) => {
            // Update the global user
            if (r) user.setUserInfo(r.user);
            else this.setState({isSignedIn: false})
            // Update the "loaded" state
            this.checkLoadedState();
          });
        });
      }
      // If the result is false then it means the user is not logged in
      else {
        // Update the state and set as "not signed in"
        this.setState({
          isSignedIn: false
        })
      }
    });

  }

  /**
   * Checks if the state has been loaded. This means:
   */
  checkLoadedState() {

    this.setState({
      isLoaded: user && user.userInfo
    })
  }

  /**
   * Called when the user clicks on the login button
   */
  onLogin() {

    this.totoSignIn.signIn().then((userInfo) => {

      console.log(userInfo);

      // Set the user
      user.setUserInfo(userInfo.user);

      // Update the state
      this.setState({
        isSignedIn: userInfo != null
      }, this.checkLoadedState)
    });
  }

  render() {

    // If the signed in check is in progress, return an empty page
    if (this.state.isSignedIn == null) return (
      // Eventually put the app logo
      <View style={styles.loginContainer}>
      </View>
    )

    // If the user isn't signed in, return a login page
    if (!this.state.isSignedIn) return (
      <View style={styles.loginContainer}>
        <TRC.TotoLoginComponent onLogin={this.onLogin} />
      </View>
    )

    // If the groceries images haven't been loaded, wait
    if (!this.state.isLoaded) return (
      <View style={styles.loginContainer}>
      </View>
    )

    return (
      <View style={{flex: 1}}>
        <StatusBar backgroundColor={TRC.TotoTheme.theme.COLOR_THEME} />
        <RootStack />
      </View>
    );
  }
}

/**
 * Styles for the app
 */
const styles = StyleSheet.create({
  loginContainer: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: TRC.TotoTheme.theme.COLOR_THEME,
  }

});
```

and..... 
# YOU ARE DONE!