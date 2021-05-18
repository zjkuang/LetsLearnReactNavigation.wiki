[[Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Previous]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/2.5-Simple-Stack:-Nested-stack)
[[Next]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/4-Modal-And-Overlay)  

In most cases simple stack is not enough for real world apps. Now let's tag and archive the branch `simple-stack` and start a new branch `bottom-tab`. We are going to make a bottom tab like this:  

![](https://github.com/zjkuang/LetsLearnReactNavigation/blob/master/doc/videos/bottom-tab.gif)

Based on the knowledge/experience we got from `simple-stack`, `bottom-tab` is quite straight forward so we don't copy code here. A couple notes here:  
(1) Hierarchy:  

![](https://github.com/zjkuang/LetsLearnReactNavigation/blob/master/doc/images/MainBottomTab.png)

(2) NavigationProp  

Similar to  
```
export type RootStackNavigationProp = StackNavigationProp<RootStackParamList>;
```
we also define & export the counterpart one for the bottom-tab
```
export type MainTabNavigationProp = BottomTabNavigationProp<MainTabParamList>;
```
both `RootStackNavigationProp` and `MainTabNavigationProp` can be used by their child screens for navigation purpose such as we did in  
components/main/he-screen/index.tsx
```
  ...
  const stackNavigation = useNavigation<HeStackNavitationProp>();
  const mainTabNavigation = useNavigation<MainTabNavigationProp>();
  ...
  const onDetailsPressed = React.useCallback(() => {
    stackNavigation.push('HeDetails', {
      number: 2,
      name: 'Helium',
      abbreviation: 'He',
      weight: 4.003,
    });
  }, [stackNavigation]);

  const onNextPressed = React.useCallback(() => {
    mainTabNavigation.navigate('Ne', {});
  }, [mainTabNavigation]);
  ...
```

We can see that to push in `HeDetails` we use `stackNavigation` and to navigate to `next` main-tab screen we use `mainTabNavigation`.

[[Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Previous]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/2.5-Simple-Stack:-Nested-stack)
[[Next]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/4-Modal-And-Overlay)