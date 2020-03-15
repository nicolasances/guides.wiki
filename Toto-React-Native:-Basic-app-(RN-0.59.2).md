This page will guide to create a **basic app**, naked, that follows the Toto Layout guidelines. <br/>
This page is part of the [Creating a React Native app](https://github.com/nicolasances/guides/wiki/Creating-a-React-Native-app--(RN-0.59.2---Xcode-9)) guide for React Native 0.59.2

## 1. App.js
Open the `App.js` file and set the following content: 
```
import React, { Component } from 'react';
import { View, Text, StatusBar } from 'react-native';
import { createStackNavigator } from 'react-navigation';
import TRC from 'toto-react-components';

import HomeScreen from 'TotoML/js/screens/HomeScreen';

const RootStack = createStackNavigator({
    Home: HomeScreen
  }, {
    navigationOptions: {
      headerTransparent: true, 
    }
  } 
);

export default class App extends Component {

  constructor(props) {
    super(props);
  }

  render() {
    return (
      <View style={{flex: 1}}>
        <StatusBar backgroundColor={TRC.TotoTheme.theme.COLOR_THEME} />
        <RootStack />
      </View>
    );
  }
}
```
The important parts are the following: 
* It is **important** that you set the `headerTransparent: true` in the navigation options of the stack navigator: this will ensure that there is **no grey line on top of the header!**

## 2. HomeScreen.js 
You need to create a `HomeScreen.js` file under `js/screens` that will contain the following: 
```
import React, {Component} from 'react';
import {StyleSheet, Text, View} from 'react-native';
import TRC from 'toto-react-components';

export default class HomeScreen extends Component<Props> {

    // Define the Navigation options
    static navigationOptions = ({navigation}) => {

      return {
        headerLeft: null,
        headerTitle: <TRC.TotoTitleBar
                        title='Toto ML Models'
                        color={TRC.TotoTheme.theme.COLOR_THEME}
                        titleColor={TRC.TotoTheme.theme.COLOR_TEXT}
                        />
      }
    }

  /**
   * Constructor of the Home Screen
   */
  constructor(props) {
    super(props);

    this.state = {
    }

  }

  componentDidMount() {
  }

  componentWillUnmount() {
  }

  render() {

    return (
      <View style={styles.container}>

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
    paddingTop: 86,
  },
});
```
Et voilà! You have yourself a naked Toto App! 