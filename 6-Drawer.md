[[Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Previous]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/5-Top-tab)
[[Next]]()  

![](https://github.com/zjkuang/LetsLearnReactNavigation/blob/master/doc/videos/drawer.gif)

# Code

components/main/he-screen/index.tsx
```
import React from 'react';
import {
  createStackNavigator,
  StackNavigationProp,
} from '@react-navigation/stack';
import {View, TouchableOpacity} from 'react-native';
import {styles} from './style';
import {useNavigation, DrawerActions} from '@react-navigation/native';
import {QuickTestButton} from '../../widgets';
import {HeDetails, HeDetailsParamList} from '../he-details';
import {MainTabNavigationProp} from '../index';
import {IconTableOfContents} from '../../../components/icons';

export type HeStackParamList = {
  HeScreen: {}; // navigation root
  HeDetails: HeDetailsParamList;
  // more navigation children can be added here
};
export type HeStackNavitationProp = StackNavigationProp<HeStackParamList>;
const HeStack = createStackNavigator<HeStackParamList>();
export const HeNavigationView = () => {
  return (
    <HeStack.Navigator>
      <HeStack.Screen name="HeScreen" component={HeRootView} />
      <HeStack.Screen name="HeDetails" component={HeDetails} />
    </HeStack.Navigator>
  );
};

export const HeRootView = () => {
  const stackNavigation = useNavigation<HeStackNavitationProp>();
  const mainTabNavigation = useNavigation<MainTabNavigationProp>();

  const onOpenDrawer = React.useCallback(() => {
    stackNavigation.dispatch(DrawerActions.toggleDrawer());
  }, [stackNavigation]);

  React.useLayoutEffect(() => {
    stackNavigation.setOptions({
      headerLeft: () => (
        <TouchableOpacity
          style={styles.navigationHeaderLeft}
          onPress={() => {
            onOpenDrawer();
          }}>
          <IconTableOfContents />
        </TouchableOpacity>
      ),
      headerTitle: 'He',
      headerTitleStyle: {
        alignSelf: 'center',
      },
    });
  }, [onOpenDrawer, stackNavigation]);

  ...

  return (
    <View style={styles.baseView}>
      <QuickTestButton title={'Details'} onPress={onDetailsPressed} />
      <QuickTestButton title={'Next'} onPress={onNextPressed} />
    </View>
  );
};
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
import {DrawerView} from '../drawer';
import {RootStackModalScreen, RootStackModalParamList} from '../modal-screen';

export type RootStackParamList = {
  Drawer?: {};
  RootStackModalScreen?: RootStackModalParamList;
};

export type RootStackNavigationProp = StackNavigationProp<RootStackParamList>;

const RootStack = createStackNavigator<RootStackParamList>();
export const RootView = () => {
  const headerMode: 'float' | 'screen' | 'none' = 'none'; // otherwise Drawer will be showing as navigation bar
  // (1) Don't forget "style={{flex: 1}}" for SafeAreaView otherwise the
  //     contents will not be seen
  // (2) Don't forget the outermost wrapper NavigationContainer for navigators
  return (
    <SafeAreaView style={styles.safeArea}>
      <NavigationContainer>
        <RootStack.Navigator headerMode={headerMode}>
          <RootStack.Screen name="Drawer" component={DrawerView} />
          <RootStack.Screen
            name="RootStackModalScreen"
            component={RootStackModalScreen}
          />
        </RootStack.Navigator>
      </NavigationContainer>
    </SafeAreaView>
  );
};
```

components/drawer/index.tsx
```
import * as React from 'react';
import {View, Text} from 'react-native';
import {FlatList, TouchableOpacity} from 'react-native-gesture-handler';
import {
  createDrawerNavigator,
  DrawerContentComponentProps,
} from '@react-navigation/drawer';
import {useNavigation, DrawerActions} from '@react-navigation/native';
import {MainTabView} from '../main';
import {styles} from './style';
import {IconClose} from '../icons';
import {RootStackNavigationProp} from '../root';

type ListItem<Id, Extra> = {
  index: number;
  id: Id;
  title?: string;
  subtitle?: string;
  extra?: Extra;
};

const drawerList: ListItem<string, undefined>[] = [
  {
    index: 0,
    id: 'feedback',
    title: 'Feedback',
  },
  {
    index: 1,
    id: 'about',
    title: 'About',
  },
];

const FlatListItemSeparator = () => {
  return <View style={styles.horizontalSeparator} />;
};

const DrawerContent = (props: DrawerContentComponentProps) => {
  const rootNavigation = useNavigation<RootStackNavigationProp>();
  return (
    <View style={styles.baseView}>
      <View style={styles.rightContainer}>
        <TouchableOpacity
          style={styles.closeButton}
          onPress={() => {
            props.navigation.dispatch(DrawerActions.closeDrawer);
          }}>
          <IconClose />
        </TouchableOpacity>
      </View>

      <FlatList
        data={drawerList}
        ListHeaderComponent={FlatListItemSeparator}
        renderItem={({item}) => {
          return (
            <TouchableOpacity
              onPress={() => {
                if (item.id === 'about') {
                  props.navigation.dispatch(DrawerActions.closeDrawer());
                  rootNavigation.navigate('RootStackModalScreen', {
                    content: 'about',
                  });
                }
              }}>
              <Text style={styles.flatListItem}>{item.title}</Text>
            </TouchableOpacity>
          );
        }}
        ItemSeparatorComponent={FlatListItemSeparator}
        keyExtractor={item => `${item.id}`}
      />
    </View>
  );
};

export type DrawerParamList = {
  MainTabScreen?: {};
};
const Drawer = createDrawerNavigator<DrawerParamList>();
export const DrawerView = () => {
  return (
    <Drawer.Navigator drawerContent={props => <DrawerContent {...props} />}>
      <Drawer.Screen name="MainTabScreen" component={MainTabView} />
    </Drawer.Navigator>
  );
};
```

# Explanation

Note that with drawer we changed the view hierarchy from `root/mainTab` to `root/drawer/mainTab`.

[[Home]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki)
[[Previous]](https://github.com/zjkuang/LetsLearnReactNavigation/wiki/5-Top-tab)
[[Next]]()  