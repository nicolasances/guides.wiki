This guide shows the steps to create a new React Native app for Toto.

### 1. Create a new React Native project
You will have to use version **0.59.2** of React Native.
```
react-native init <name of the app> --version 0.59.2
```
That  done, install React Navigation, but use version **2.x** (in this case 2.18.3). This because versions > 3 use react-native-gesture-handler, which causes a lot of compatibility problems with that version of React Native. <br/>
You can find documentation for that version of react-navigation [here](https://reactnavigation.org/docs/2.x/getting-started).
```
npm install --save react-navigation@2.18.3
```
Ok, now install `toto-react-components`: that's just a bunch of visual libraries and styles useful to keep the same style across Toto apps.
```
npm install --save toto-react-components
```