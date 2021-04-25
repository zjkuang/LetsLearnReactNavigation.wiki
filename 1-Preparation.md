[[Back to Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/0---Home)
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

Later when we import icons from `react-native-vector-icons` for the first time, there could be a runtime error for iOS something like `Unrecognized font family 'FontXxx'`, and for Android the icons could be invisible. Let's [fix them right now](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/1.1-Fix-eact-native-vector-icons-issue) to avoid future frustrations.  

Again, Congratulations! We are ready to start our journey with React Navigation!  

[[Back to Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/0---Home)
[[Previous]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Next]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/2-Simple-Stack)