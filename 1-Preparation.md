[[Back to Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Previous]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Next]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/2-Simple-Stack)

Let's start from scratch.

# Create an app with TypeScript template

Open the Terminal of your Mac, `cd` to the folder in which you want to create your new React Native app, (e.g. I used to create all my apps in `~/github/`, then I would `cd ~/github`)  
```
npx react-native init <your-app-name> --template react-native-template-typescript
```
After a few minutes a new React Native in TypeScript will be created. Then you can run it by  
```
cd <your-app-name>
yarn ios
yarn android
```
> For the first time running you new React Native app on Android Emulator, it may fail with an error something like
> ```
> Could not determine the dependencies of task ':app:installDebug'.
> ```
> Try to run android project from Android Studio for the first time and then quit Android Studio and let the Emulator remain open, run `yarn android` again.
Unless otherwise specified, all the Terminal commands in this doc are supposed to be run from the folder of <your-app-name>.

# Remove the template contents

Once it runs successfully on both iOS Simulator and Android Emulator, we can remove the template contents. Now open your app folder in VisualStudio Code and then open App.tsx, replace the contents in App.tsx with
```
import React from 'react';

const App = () => {
  return <></>;
};

export default App;
```
Run it again and you shall see a white screen. Now this is our clean start point.

# Create a GitHub repository for the app

In [GitHub](https://github.com) create a new repository with the same name of <your-app-name> _**with NO README, NO .gitignore**_.
```
cd <your-app-name>
git init
git add .
git commit -m 'initial'
git remote add origin https://github.com/<your-github-user-name>/<your-app-name>.git
(or `git remote add origin git@github.com:<your-github-user-name>/<your-app-name>.git`, depending on how your git was set up.)  
git push -u origin master
```
Congratulations! You have your first empty React Native app in TypeScript ready to go.

# Install some most frequently used React Navigation packages

Now run the following commands to add some most frequently used React Navigation packages such as stack, bottom-tab, top-tab and their corresponding dependencies.
```
yarn add @react-navigation/native react-native-reanimated react-native-gesture-handler react-native-screens react-native-safe-area-context @react-native-community/masked-view @react-navigation/stack @react-navigation/bottom-tabs @react-navigation/material-top-tabs react-native-tab-view react-native-pager-view
cd ios && pod install && cd ..
```
> Each time we `yarn add <some-package>`, don't forget `cd ios && pod install && cd ..`, which installs corresponding pods for the iOS app.

# Install oblador icons

Now run the following commands to add an icon library to our app.
```
yarn add react-native-vector-icons @types/react-native-vector-icons
cd ios && pod install && cd ..
```
> You can visit the [gallery](https://oblador.github.io/react-native-vector-icons/) to search for icons you need.

Later when we import icons from `react-native-vector-icons` for the first time, there could be a runtime error for iOS something like `Unrecognized font family 'FontXxx'`, and for Android the icons could be invisible. Let fix them immediately after we did `yarn add` to avoid future frustrations.  

## iOS fix

There are some font files in `react-native-vector-icons` package and we need to add them to our iOS project. (Let's say I have created my app in folder `~/github/` with app name `LetsLearnReactNavigation`, so the home folder of our app is `~/github/LetsLearnReactNavigation/`)

(1) Open our app's iOS workspace (`~/github/LetsLearnReactNavigation/ios/LetsLearnReactNavigation.xcworkspace`) in Xcode.  
(2) In your Mac's Finder, find the Fonts folder in `~/github/LetsLearnReactNavigation/node_modules/react-native-vector-icons/`.  

![](https://github.com/zjkuang/LetsLearnReactNavigation/blob/master/doc/images/vector-font-location.png)  

(3) Drag Fonts folder and drop it in Xcode's app project, let it be under the folder of `LetsLearnReactNavigation`. When Dropping it, uncheck `Copy items if needed` and select `Create folder references` instead of `Create groups`  

![](https://github.com/zjkuang/LetsLearnReactNavigation/blob/master/doc/images/font-in-project.png)  

![](https://github.com/zjkuang/LetsLearnReactNavigation/blob/master/doc/images/font-drag-n-drop-settings.png)  

(4) Copy and paste this into your iOS project's `Info.plist`
```
  <key>UIAppFonts</key>
  <array>
    <string>AntDesign.ttf</string>
    <string>Entypo.ttf</string>
    <string>EvilIcons.ttf</string>
    <string>Feather.ttf</string>
    <string>FontAwesome.ttf</string>
    <string>FontAwesome5_Brands.ttf</string>
    <string>FontAwesome5_Regular.ttf</string>
    <string>FontAwesome5_Solid.ttf</string>
    <string>Fontisto.ttf</string>
    <string>Foundation.ttf</string>
    <string>Ionicons.ttf</string>
    <string>MaterialIcons.ttf</string>
    <string>MaterialCommunityIcons.ttf</string>
    <string>SimpleLineIcons.ttf</string>
    <string>Octicons.ttf</string>
    <string>Zocial.ttf</string>
  </array>
```
and then you can see your Info.plist have `Fonts provided by application` like this  

![](https://github.com/zjkuang/LetsLearnReactNavigation/blob/master/doc/images/font-in-InfoPlist.png)

## Android fix

Edit android/app/build.gradle ( NOT android/build.gradle ) and add the following to the very end of the file:
```
apply from: "../../node_modules/react-native-vector-icons/fonts.gradle"
```

## Verify the fix

Since we have modified the native projects for iOS and Android, we need to `yarn ios` and `yarn android` to rebuild and run.  

Again, Congratulations! We are ready to start our journey with React Navigation!  

[[Back to Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Previous]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Next]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/2-Simple-Stack)