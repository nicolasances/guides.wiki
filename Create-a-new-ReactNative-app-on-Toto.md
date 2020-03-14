This guide shows the steps to create a new React Native app for Toto.

### 1. Create a new React Native project
You will have to use version **0.59.2** of React Native.
```
react-native init <name of the app> --version 0.59.2
```
If you run the app in Xcode (import the *.xcodeproj* file), everything should be working. 

That  done, install React Navigation, but use version **2.x** (in this case 2.18.3). This because versions > 3 use react-native-gesture-handler, which causes a lot of compatibility problems with that version of React Native. <br/>
You can find documentation for that version of react-navigation [here](https://reactnavigation.org/docs/2.x/getting-started).
```
npm install --save react-navigation@2.18.3
```
Follow this [tutorial](https://reactnavigation.org/docs/2.x/getting-started) to integrate a very basic navigation (home screen) in the app. <br/>
If you run it, everything should be fine.

Now we're going to install Google Sign in. <br/> 
That's a bit longer. Start by installing the package. Use version **1.2.2** cause that is compatible with the Google SignIn SDK **version 4.4.0** that is the one that is compatible with Xcode 9. 
```
npm install --save react-native-google-signin@1.2.2
```
That done, create a `PodFile` in the `ios` folder. 

Ok, now install `toto-react-components`: that's just a bunch of visual libraries and styles useful to keep the same style across Toto apps. <br/>
On top of that (for compatibility) you need to install other libraries as well: 
```
npm install --save toto-react-components
npm install --save moment
```
Note that the versions are pretty important, cause there's a lot of incompatibility issues that come from using the wrong version.
By adding the following line in any .js file, you'll be able to start using TotoReactComponents!
``` 
import TRC from 'toto-react-components';
```