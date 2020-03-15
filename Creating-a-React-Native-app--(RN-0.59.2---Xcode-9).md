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

Now we're going to install **Google Sign in**. <br/> 
That's a bit longer, but follow the [Install Google SignIn guide for Xcode 9 and React Native 0.59.2](https://github.com/nicolasances/guides/wiki/React-0.59.2---Xcode-9---Google-SignIn)

Ok, now install `toto-react-components`: that's just a bunch of visual libraries and styles useful to keep the same style across Toto apps. <br/>
On top of that (for compatibility) you need to install other libraries as well: 
```
npm install --save toto-react-components
npm install --save moment
```

By adding the following line in any .js file, you'll be able to start using TotoReactComponents!
``` 
import TRC from 'toto-react-components';
```
### 2. Setup the layout and follow these tutorials
To apply the Toto Layout, these are the basic guides that you can follow: 
* [Basic Naked App](https://github.com/nicolasances/guides/wiki/Toto-React-Native:-Basic-app-(RN-0.59.2)): it's a guide to setup the super basics of a Toto App: a Home Screen and the App.js 
* [Setup ART](https://github.com/nicolasances/guides/wiki/Configure-ART-in-a-React-Native-app) (if you need it)

### 3. Add Google Sign in for user authentication
To add Google SignIn, if you have followed the above steps and imported the packages and linked them in Xcode, you can follow this guide, that will help you **setup Firebase and Google SignIn**: 
* [Setup GoogleSignIn for a iOS app](https://github.com/nicolasances/guides/wiki/Configure-Firebase-&-GoogleSignIn-for-iOS)

### 4. Deploy the app
#### iOS
Create an icon for your app! <br/>
Then: 
 * Use a site like [MakeAppIcon](https://makeappicon.com/) to create the images in all sizes for iOS
 * Follow [this tutorial](https://stackoverflow.com/questions/28170520/ios-how-to-set-app-icon-and-launch-images/45122603#45122603) to **set the icon in Xcode**
 * Fix the splash screen of the app in Xcode (LaunchScreen.xib)

To deploy on iOS: 
* Create the package by selecting `Product > Archive`
* In the Archive, do `Export`, then select `Ad hoc`, then `Automatically manage signing`
* When the package is ready, click `Export` and choose the target folder
* Then, in `Window > Devices and Simulators` select your iPhone and deploy the **IPA** package to it! 

You're done! 

Some typical problems: 
* **Signing the package**: remember to sign the package! Do that by going in `General > Signing` and by selecting the *Team*
* **Bitcode**: sometimes you'll see some errors in the build related to bitcode incompatibility. To fix that, **turn off bitcode** by going in `Build Settings > Build Options > Enable Bitcode` and select **No**