This guide shows the steps to create a new React Native app for Toto.

### 1. Create a new React Native project
#### 1.1 Project
To do that follow these steps: 
> create a new app folder

Run the following command. <br/>
Note: it's **important** to use **version 0.59.2**, otherwise an upgrade of XCode will be needed! 
```
react-native init <name of the app> --version 0.59.2
```
Now your project has been created! 

Now you need to configure **CocoaPods**: 
> Create a PodFile called `PodFile` in the `ios` folder

The PodFile should contain the following (replace with your project name): 
```
# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'

target 'TotoML' do
    # Uncomment the next line if you're using Swift or would like to use dynamic frameworks
    # use_frameworks!
  
    # Pods for TotoML
    pod 'GoogleSignIn', '~> 4.4.0'
  
    target 'TotoML-tvOSTests' do
      inherit! :search_paths
      # Pods for testing
    end
  
    target 'TotoMLTests' do
      inherit! :search_paths
      # Pods for testing
    end
  
  end
  
  target 'TotoML-tvOS' do
    # Uncomment the next line if you're using Swift or would like to use dynamic frameworks
    # use_frameworks!
  
  end
```
Then, from the shell run 
```
pod install 
```
#### 1.1 NPM & Library linking
Now, **import the npm libraries** that are needed for the basic Toto Setup: 
```
npm install --save toto-react-components
npm install --save react-navigation 
npm install --save react-native-gesture-handler
npm install --save moment
npm install --save react-native-google-signin
npm install --save react-native-screens
```
**IMPORTANT: make sure you have**: 
* version **1.3.0** of react-native-gesture-hander or the Build will break (not finding React/RCTRootContentView.h)
* version **1.2.2** of react-native-google-signin or the Build will break (multiple errors)

Now it's the time to **LINK LIBRARIES**! <br/>
Link the following libraries: 
* react-native-gesture-handler
* react-native-google-signin

To do that: 
* Link from shell: 
```
react-native link react-native-gesture-handler
react-native link react-native-google-signin
```
* Open XCode
* Copy the file `RNGestureHandler.xcodeproj` (that you find under `<AppFolder>/node_modules/react-native-gesture-handler/ios/`) to Xcode in the `Libraries` folder.
* In XCode, in the project, go to the tab `Build phases > Link Binary with Libraries` and add (button `+`) the `libRNGestureHandler.a`


### 2. Setup of the Basics
You're now going to setup the basics: 
* Basic views
* Login 

#### 2.1 App.js
In the `App.js` file add `toto-react-components`: it holds the basic classes needed for a Toto layout.
```
import React, {Component} from 'react';
import {Platform, View, StyleSheet, AppState, StatusBar} from 'react-native';
import { createStackNavigator, createAppContainer } from 'react-navigation';

import TRC from 'toto-react-components';

import user from './js/User';
```
After that create the Navigation: 
```
const AppNavigator = createStackNavigator({

  HomeScreen: {screen: HomeScreen},

}, {
  initialRouteName: 'HomeScreen',
  defaultNavigationOptions: {
    headerStyle: {
      elevation: 0,
      backgroundColor: TRC.TotoTheme.theme.COLOR_THEME,
    },
  },
});

const AppContainer = createAppContainer(AppNavigator);
```
Also add the **client ID** that you registered in Firebase. 
```
const clientId = (Platform.OS == 'android') ? '209706877536-2hkg1qkvpsokqls7p78lbjahvqfknhh4.apps.googleusercontent.com' : '209706877536-ib0fd6co73jetqqjstq5tv9facsulf52.apps.googleusercontent.com';
```
Follows the rest of the `App.js` class: 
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

  checkLoadedState() {

    this.setState({
      isLoaded: user && user.userInfo
    })
  }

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
        <AppContainer />
        <TRC.TotoNotification />
      </View>
    );
  }
}

const styles = StyleSheet.create({
  loginContainer: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: TRC.TotoTheme.theme.COLOR_THEME,
  }

});
```
#### 2.2 User.js
Create the file `User.js` with this content: 
```
class User {

  setUserInfo(userInfo) {

    this.userInfo = userInfo;

  }

}

export default new User();
```
#### 2.3 HomeScreen.js
Create a `HomeScreen.js` file: it will contain your first screen (home).
```
import React, {Component} from 'react';
import {StyleSheet, Text, View} from 'react-native';
import TRC from 'toto-react-components';

export default class HomeScreen extends Component<Props> {

  // Define the Navigation options
  static navigationOptions = ({navigation}) => {

    return {
      headerTitle: <TRC.TotoTitleBar
                      title='Toto Machine Learning'
                      color={TRC.TotoTheme.theme.COLOR_THEME}
                      titleColor={TRC.TotoTheme.theme.COLOR_TEXT}
                      />
    }
  }

  constructor(props) {
    super(props);

    this.state = {
    }
  }

  render() {

    return (
      <View style={styles.container}>

        <Text>Welcome to Toto!!</Text>

      </View>
    );
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    flexDirection: 'column',
    justifyContent: 'flex-start',
    backgroundColor: TRC.TotoTheme.theme.COLOR_THEME,
    paddingTop: 24,
  },
});
```