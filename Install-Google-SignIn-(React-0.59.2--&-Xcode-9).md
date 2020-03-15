This guide helps installing **Google SignIn v.4.4.0** on the following stack:
* React Native 0.59.2
* Xcode 9

It is based on this [guide](https://github.com/react-native-community/google-signin/blob/master/docs/ios-guide.md).

The first step is installing **version 1.2.2** of `react-native-google-signin`: 
```
npm install --save react-native-google-signin@1.2.2
```

Also, link the library: 
```
react-native link react-native-google-signin
```

That done, you'll need to configure a Pod for this to work.<br/>
To do that, **create a PodFile** in the `ios` folder. The PodFile will have to contain the following: 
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

When that is done, do the following: 
```
cd ios
pod install
```
**Note** that we're using **version 4.4.0** of the Google SignIn SDK! That's IMPORTANT because newest versions (e.g. 5.0.0) are **not compatible with Xcode 9**

That should have configured everything! 