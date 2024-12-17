**appcenter-cli 설치 및 로그인**

```shell
$ npm install --location=global appcenter-cli
$ appcenter login
```

<br/>

## Create apps

```shell
# 개인:
# appcenter apps create -d ${APP_NAME}-${OS_SUFFIX} -o ${OS} -p ${PLATFORM}
$ appcenter apps create -d react-native-playground-android -o Android -p React-Native
$ appcenter apps create -d react-native-playground-ios -o iOS -p React-Native

# 조직:
# appcenter orgs apps create -d ${APP_NAME}-${OS_SUFFIX} -o ${OS} -p ${PLATFORM} -n ${ORG_NAME}
$ appcenter orgs apps create -d react-native-playground-android -o Android -p React-Native -n Playground
$ appcenter orgs apps create -d react-native-playground-ios -o iOS -p React-Native -n Playground
```

OS: ["Android", "iOS"]

PLATFORM: "React-Native"

<br/>

## Issue multiple deployment key

```shell
# appcenter codepush deployment add [-a|--app <arg>] <new-deployment-name>
$ appcenter codepush deployment add -a playground/react-native-playground-android Development
$ appcenter codepush deployment add -a playground/react-native-playground-android Production
$ appcenter codepush deployment add -a playground/react-native-playground-ios Development
$ appcenter codepush deployment add -a playground/react-native-playground-ios Production

# Check keys
$ appcenter codepush deployment list -a playground/react-native-playground-android -k
$ appcenter codepush deployment list -a playground/react-native-playground-ios -k
```

Deployment Name: ["Development", "Production]

<br/>

## Add the SDK to the project

```shell
# ~/PROJECT_ROOT
$ yarn add appcenter appcenter-analytics appcenter-crashes

$ cd ios && pod install && cd ..
```

<br/>

## Integrate the SDK

**Android**

`android/app/src/main/assets/` 경로에 appcenter-config.json 파일 생성 후 android 시크릿 키 추가.

```json
{
  "app_secret": "{Your app secret here}"
}
```

`res/values/strings.xml` 파일 내용중 아래 코드 추가.

```xml
<string name="appCenterCrashes_whenToSendCrashes" moduleConfig="true" translatable="false">DO_NOT_ASK_JAVASCRIPT</string>
<string name="appCenterAnalytics_whenToEnableAnalytics" moduleConfig="true" translatable="false">ALWAYS_SEND</string>
```

**iOS**


`ios/<ProjectName>/`경로에 Xcode를 통해 AppCenter-Config.plist 파일 생성 후 ios 시크릿 키 추가.

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "https://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>AppSecret</key>
    <string>{Your app secret here}</string>
  </dict>
</plist>
```

기존 AppDelegate.m 파일을 아래 주석과 코드를 참조하여 수정.

```
// 상단에 import문 추가
#import <AppCenterReactNative.h>
#import <AppCenterReactNativeAnalytics.h>
#import <AppCenterReactNativeCrashes.h>
#import <CodePush/CodePush.h>

...

// `didFinishLaunchingWithOptions` 메서드 내부 상단에 추가
[AppCenterReactNative register];
[AppCenterReactNativeAnalytics registerWithInitiallyEnabled:true];
[AppCenterReactNativeCrashes registerWithAutomaticProcessing];

...

#if DEBUG
  return [[RCTBundleURLProvider sharedSettings] jsBundleURLForBundleRoot:@"index"];
#else
  // return [[NSBundle mainBundle] URLForResource:@"main" withExtension:@"jsbundle"];
  return [CodePush bundleURL]; // 위 코드 주석 후 추가
#endif
```

<br/>

## Install react-native-code-push

```shell
$ yarn add react-native-code-push

$ cd ios && pod install && cd ..
```

**Android**

android/settings.gradle 파일을 아래 내용과 코드를 참조하여 수정.

```gradle
include ':app', ':react-native-code-push'
project(':react-native-code-push').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-code-push/android/app')
```


android/app/build.gradle 파일을 아래 내용과 코드를 참조하여 수정.

```gradle
android {
   ...
   defaultConfig {
      ...
      resValue "string", "CODE_PUSH_APK_BUILD_TIME", String.format("\"%d\"", System.currentTimeMillis()) // add
   }
   productFlavors {
      production {
         resValue "string", "CodePushDeploymentKey", "xxx" // add
      }
      development {
         resValue "string", "CodePushDeploymentKey", "xxx" // add
      }
   }
   ...
}

...

apply from: "../../node_modules/react-native-code-push/android/codepush.gradle" // add
```

MainApplication.java 파일을 아래 내용과 코드를 참조하여 수정.

```java
import com.microsoft.codepush.react.CodePush;

public class MainApplication ... {
   ...
   private final ReactNativeHost mReactNativeHost = new ReactNativeHost(this) {
      ...
      @Override
      protected String getJSBundleFile() { 
        return CodePush.getJSBundleFile();
      }
   }
```

**iOS**

Xcode를 통해 새로운 User-Defined 추가한다. 키는 `CODE_PUSH_DEPLOYMENT_KEY`로 하고 각 빌드 환경에 맞게 추가한다.

TARGETS > PROJECT > Build Settings > + (Add User-Defined Setting)

![image](https://github.com/user-attachments/assets/b69694ca-d3ed-4758-ac94-f5a6d6a26207)


<br/>

마지막으로 pakage.json 파일에 코드푸시 명령어를 추가하면 완료.

```json
"script": {
  "codepush:android:dev": "appcenter codepush release-react -a playground/playground-android -d Development -t $(grep AOS_APP_VERSION .env.development | cut -d '=' -f2)",
    "codepush:android:pro": "appcenter codepush release-react -a playground/playground-android -d Production -t $(grep AOS_APP_VERSION env/.env.production | cut -d '=' -f2)",
  "codepush:ios:dev": "appcenter codepush release-react -a playground/playground-ios -d Development -c Development -t $(grep IOS_APP_VERSION .env.development | cut -d '=' -f2)",
  "codepush:ios:pro": "appcenter codepush release-react -a playground/playground-ios -d Release -c Production -t $(grep IOS_APP_VERSION .env | cut -d '=' -f2)"
}
```