[[Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Previous]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/4.3-In-screen-Overlay)
[[Next]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/6-Drawer)  

![](https://github.com/zjkuang/LetsLearnReactNavigation/blob/master/doc/videos/top-tab.gif)

# Code

components/main/top-tab-screen/**  

components/main/settings-screen/index.tsx
```
import React from 'react';
import {
  createStackNavigator,
  StackNavigationProp,
} from '@react-navigation/stack';
import {Text, View} from 'react-native';
import {styles} from './style';
import {useNavigation} from '@react-navigation/native';
import {QuickTestButton} from '../../widgets';
import {
  TopTabScreenParamList,
  TopTabScreen,
  TopTabTitle,
} from '../top-tab-screen';

export type SettingsStackParamList = {
  SettingsScreen: {}; // navigation root
  TopTabScreen: TopTabScreenParamList;
  // more navigation children can be added here
};
export type SettingsStackNavitationProp =
  StackNavigationProp<SettingsStackParamList>;
const SettingsStack = createStackNavigator<SettingsStackParamList>();
export const SettingsNavigationView = () => {
  return (
    <SettingsStack.Navigator>
      <SettingsStack.Screen
        name="SettingsScreen"
        component={SettingsRootView}
      />
      <SettingsStack.Screen name="TopTabScreen" component={TopTabScreen} />
    </SettingsStack.Navigator>
  );
};

export const SettingsRootView = () => {
  const stackNavigation = useNavigation<SettingsStackNavitationProp>();

  React.useLayoutEffect(() => {
    stackNavigation.setOptions({
      headerTitle: 'Settings',
      headerTitleStyle: {
        alignSelf: 'center',
      },
    });
  }, [stackNavigation]);

  const onTopTabButtonPressed = React.useCallback(
    (context: TopTabTitle) => {
      stackNavigation.push('TopTabScreen', {initialTab: context});
    },
    [stackNavigation],
  );

  return (
    <View style={styles.baseView}>
      <View style={styles.topTabPanel}>
        <Text style={styles.topTabLabel}>Top-Tab</Text>
        <View style={styles.topTabButtonsContainer}>
          <QuickTestButton
            title={'One'}
            onPress={() => {
              onTopTabButtonPressed('One');
            }}
          />
          <QuickTestButton
            title={'Two'}
            onPress={() => {
              onTopTabButtonPressed('Two');
            }}
          />
          <QuickTestButton
            title={'Three'}
            onPress={() => {
              onTopTabButtonPressed('Three');
            }}
          />
        </View>
      </View>
    </View>
  );
};
```

[[Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Previous]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/4.3-In-screen-Overlay)
[[Next]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/6-Drawer)