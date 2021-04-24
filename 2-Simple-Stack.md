[[Back to Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Previous]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/1-Preparation)
[[Next]]()


In this section we are going to create a simple navigation stack with one Home Screen and a Details Screen. In Home Screen there will be a button "Details" to push the Detail Screen.

# Prepare the RootView

App.tsx
```
import React from 'react';
import {RootView} from './components/root';

const App = () => {
  return (
    <>
      <RootView />
    </>
  );
};

export default App;
```

components/root/index.tsx
```
import React from 'react';
import {SafeAreaView} from 'react-native';
import {styles} from './style';
import {NavigationContainer} from '@react-navigation/native';
import {
  createStackNavigator,
  StackNavigationProp,
} from '@react-navigation/stack';
import {HomeScreen} from '../home-screen';
import {HomeDetails} from '../home-details';

export type RootStackParamList = {
  HomeScreen: {};
  HomeDetails: {};
};

export type RootStackNavigationProp = StackNavigationProp<RootStackParamList>;

const RootStack = createStackNavigator<RootStackParamList>();
export const RootView = () => {
  // (1) Don't forget "style={{flex: 1}}" for SafeAreaView otherwise the
  //     contents will not be seen
  // (2) Don't forget the outermost wrapper NavigationContainer for navigators
  return (
    <SafeAreaView style={styles.safeArea}>
      <NavigationContainer>
        <RootStack.Navigator>
          <RootStack.Screen name="HomeScreen" component={HomeScreen} />
          <RootStack.Screen name="HomeDetails" component={HomeDetails} />
        </RootStack.Navigator>
      </NavigationContainer>
    </SafeAreaView>
  );
};
```

components/home-screen/index.tsx
```
import React from 'react';
import {View} from 'react-native';
import {styles} from './style';
import {useNavigation} from '@react-navigation/native';
import {RootStackNavigationProp} from '../root';
import {QuickTestButton} from '../widgets';

export type HomeScreenProps = {
  headerTitle?: string;
};
export const HomeScreen = (props: HomeScreenProps) => {
  const stackNavigation = useNavigation<RootStackNavigationProp>();

  React.useLayoutEffect(() => {
    stackNavigation.setOptions({
      headerTitle: 'Home',
    });
  }, [props.headerTitle, stackNavigation]);

  const onDetailsButtonPressed = React.useCallback(() => {
    stackNavigation.push('HomeDetails', {});
  }, [stackNavigation]);

  return (
    <View style={styles.baseView}>
      <QuickTestButton title={'Details'} onPress={onDetailsButtonPressed} />
    </View>
  );
};
```

components/home-details/index.tsx
```
import React from 'react';
import {View} from 'react-native';
import {useNavigation} from '@react-navigation/native';
import {styles} from './style';
import {RootStackNavigationProp} from '../root';
import {QuickTestButton} from '../widgets';

export const HomeDetails = () => {
  const navigation = useNavigation();
  const stackNavigation = useNavigation<RootStackNavigationProp>();

  React.useLayoutEffect(() => {
    let title = 'Details';
    stackNavigation.setOptions({
      headerTitle: title,
    });
  }, [stackNavigation]);

  const onBackButtonPressed = React.useCallback(() => {
    navigation.goBack();
  }, [navigation]);

  const onHomeButtonPressed = React.useCallback(() => {
    stackNavigation.navigate('HomeScreen', {});
  }, [stackNavigation]);

  return (
    <View style={styles.baseView}>
      <QuickTestButton title={'Back'} onPress={onBackButtonPressed} />
      <QuickTestButton title={'Home'} onPress={onHomeButtonPressed} />
    </View>
  );
};
```

[[Back to Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Previous]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/1-Preparation)
[[Next]]()