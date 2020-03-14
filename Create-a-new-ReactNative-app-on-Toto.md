This guide shows the steps to create a new React Native app for Toto.

### 1. Create a new React Native project
To do that follow these steps: 
> create a new app folder

Run the following command. <br/>
Note: it's **important** to use **version 0.59.2**, otherwise an upgrade of XCode will be needed! 
```
react-native init <name of the app> --version 0.59.2
```
Now your project has been created! 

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