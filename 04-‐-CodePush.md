Install
Install appcenter-cli

$ npm install --location=global appcenter-cli

# App Center login
$ appcenter login
Create apps

OS: ["Android", "iOS"]

PLATFORM: "React-Native"

# 개인:
# appcenter apps create -d ${APP_NAME}-${OS_SUFFIX} -o ${OS} -p ${PLATFORM}

$ appcenter apps create -d react-native-boilerplate-android -o Android -p React-Native
$ appcenter apps create -d react-native-boilerplate-ios -o iOS -p React-Native

# 조직:
# appcenter orgs apps create -d ${APP_NAME}-${OS_SUFFIX} -o ${OS} -p ${PLATFORM} -n ${ORG_NAME}

$ appcenter orgs apps create -d react-native-boilerplate-android -o Android -p React-Native -n Slogup
$ appcenter orgs apps create -d react-native-boilerplate-ios -o iOS -p React-Native -n Slogup
Issue multiple deployment key

Deployment Name: ["Development", "Production]

# appcenter codepush deployment add [-a|--app <arg>] <new-deployment-name>
$ appcenter codepush deployment add -a slogup/react-native-boilerplate-android Development
$ appcenter codepush deployment add -a slogup/react-native-boilerplate-android Production
$ appcenter codepush deployment add -a slogup/react-native-boilerplate-ios Development
$ appcenter codepush deployment add -a slogup/react-native-boilerplate-ios Production

# Check keys
$ appcenter codepush deployment list -a slogup/react-native-boilerplate-android -k
$ appcenter codepush deployment list -a slogup/react-native-boilerplate-ios -k
Add the SDK to the project

# ~/PROJECT_ROOT
$ yarn add appcenter appcenter-analytics appcenter-crashes

$ cd ios && pod install && cd ..
Integrate the SDK

Android:

Create a new file with the filename appcenter-config.json in android/app/src/main/assets/ with the following content:

{
  "app_secret": "{Your app secret here}"
}
Modify the app's res/values/strings.xml to include the following lines:

<string name="appCenterCrashes_whenToSendCrashes" moduleConfig="true" translatable="false">DO_NOT_ASK_JAVASCRIPT</string>
<string name="appCenterAnalytics_whenToEnableAnalytics" moduleConfig="true" translatable="false">ALWAYS_SEND</string>
iOS:

Create a new file with the name AppCenter-Config.plist with the following content. Don't forget to add this file to the Xcode project (right-click the app in Xcode and click Add files to ...).

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "https://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>AppSecret</key>
    <string>{Your app secret here}</string>
  </dict>
</plist>
Modify the app's AppDelegate.m file to include code for starting SDK:

Add these lines to import section above the #if DEBUG or #ifdef FB_SONARKIT_ENABLED declaration (if present):

#import <AppCenterReactNative.h>
#import <AppCenterReactNativeAnalytics.h>
#import <AppCenterReactNativeCrashes.h>
Add these lines to the didFinishLaunchingWithOptions method

[AppCenterReactNative register];
[AppCenterReactNativeAnalytics registerWithInitiallyEnabled:true];
[AppCenterReactNativeCrashes registerWithAutomaticProcessing];
Install react-native-code-push

$ yarn add react-native-code-push

$ cd ios && pod install && cd ..
Android:

In your android/settings.gradle file, make the following additions at the end of the file:

...
include ':app', ':react-native-code-push'
project(':react-native-code-push').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-code-push/android/app')
In your android/app/build.gradle file, add the codepush.gradle file as an additional build task definition underneath react.gradle:

android {
   ...
   defaultConfig {
      ...
      resValue "string", "CODE_PUSH_APK_BUILD_TIME", String.format("\"%d\"", System.currentTimeMillis())
   }
   productFlavors {
      production {
         ...
         resValue "string", "CodePushDeploymentKey", "xxx"
      }
      development {
         ...
         resValue "string", "CodePushDeploymentKey", "xxx"
      }
   }
   ...
}

...
apply from: "../../node_modules/react-native/react.gradle"
apply from: "../../node_modules/react-native-code-push/android/codepush.gradle"
Update the MainApplication.java file to use CodePush via the following changes:

import com.microsoft.codepush.react.CodePush;

public class MainApplication ... {
   ...
   private final ReactNativeHost mReactNativeHost = new ReactNativeHost(this) {
      ...
      @Override
      protected String getJSBundleFile() { return CodePush.getJSBundleFile(); }
   }
iOS:

Open up the AppDelegate.m file, and add an import statement for the CodePush headers:

#import <CodePush/CodePush.h>
Find the following line of code, which sets the source URL for bridge for production releases, Replace it with this line::

- (NSURL *)sourceURLForBridge:(RCTBridge *)bridge
{
#if DEBUG
   return [[RCTBundleURLProvider sharedSettings] jsBundleURLForBundleRoot:@"index" fallbackResource:nil];
#else
   //  return [[NSBundle mainBundle] URLForResource:@"main" withExtension:@"jsbundle"];
   return [CodePush bundleURL];
#endif
}
Add CodePushDeploymentKey in Info.plist

Define CODE_PUSH_DEPLOYMENT_KEY in each build configurations (PROJECT > Build Settings > + (Add User-Defined Setting))
Add CodePushDeploymentKey as a key, $(CODE_PUSH_DEPLOYMENT_KEY) as a value in Info.plist
Wrap your root component (ex: App.tsx) with the codePush higher-order component:

import CodePush, { CodePushOptions } from 'react-native-code-push';

const codePushOptions: CodePushOptions = {
  checkFrequency: CodePush.CheckFrequency.ON_APP_RESUME, // or ON_APP_START, MANUAL
};

...

export default CodePush(codePushOptions)(App); // CodePush HOC
Releasing updates:

# <ownerName>/<appName> : [react-native-boilerplate-android, react-native-boilerplate-ios]
# <deployment>: [Development, Production]
# <configuration>: iOS configuration name [DevelopmentRelease, ProductionRelease]
# -m : madatory update
appcenter codepush release-react -a <ownerName>/<appName> -d <deployment> -c <configuration> -m --description <message>
Add script in pakage.json

"script": {
   "codepush:android:dev": "appcenter codepush release-react -a jessehj/react-native-boilerplate-android -d Development",
   "codepush:android:pro": "appcenter codepush release-react -a jessehj/react-native-boilerplate-android -d Production",
   "codepush:ios:dev": "appcenter codepush release-react -a jessehj/react-native-boilerplate-ios -d Development -c DevelopmentRelease",
   "codepush:ios:pro": "appcenter codepush release-react -a jessehj/react-native-boilerplate-ios -d Production -c ProductionRelease",
   "codepush:android:status": "appcenter codepush deployment list -a jessehj/react-native-boilerplate-android",
   "codepush:ios:status": "appcenter codepush deployment list -a jessehj/react-native-boilerplate-ios",
}
yarn codepush:android:dev --description 'Modify layout styles'