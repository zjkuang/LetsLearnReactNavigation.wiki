[[Back to Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)  

Now we need to install some necessary packages for our navigation structure.

### Install some most frequently used React Navigation packages

Now run the following commands to add some most frequently used React Navigation packages such as stack, bottom-tab, top-tab and their corresponding dependencies.
```
yarn add @react-navigation/native react-native-reanimated react-native-gesture-handler react-native-screens react-native-safe-area-context @react-native-community/masked-view @react-navigation/stack @react-navigation/bottom-tabs @react-navigation/material-top-tabs react-native-tab-view react-native-pager-view
cd ios && pod install && cd ..
```
> Each time we `yarn add <some-package>`, don't forget `cd ios && pod install && cd ..`, which installs corresponding pods for the iOS app.

### Install oblador icons

Now run the following commands to add an icon library to our app.
```
yarn add react-native-vector-icons @types/react-native-vector-icons
cd ios && pod install && cd ..
```
[[Back to Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)