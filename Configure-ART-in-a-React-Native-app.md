This guide will explain how to setup ART in a React Native app. 

First, install the package: 
```
npm install art --save
```
Then, link it! 
```
react-native link art
```
Remember to do the manual linking too: 
* Find the `ART.xcodeproj` under `node_modules/react-native/Libraries/ART'
* Copy it in **Xcode** under the `Libraries` folder
* Go to `Build Phases > Link Binary with Libraries` and **add it**

And that's it!! 