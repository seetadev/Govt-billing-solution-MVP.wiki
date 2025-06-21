Welcome to the Govt-billing-solution-MVP wiki!

Learning from an existing set-up

# Ionic 3 Android Template

## Ionic Installation ##
--------------

*  Follow this [documentation](https://ionicframework.com/docs/intro/installation/) for installing ionic and cordova


## Project Setup ##
--------------

* Create a new ionic project.  `ionic start <appname> tabs`
* Add platform. `ionic platform add android`
* Copy the `src` folder and replace in your project.
* Match this [package.json](https://bitbucket.org/aspiringappsteam/android-ionic3/src/056d52b9be6e105032ca7aae16613c0fb0add3b4/package.json?at=master&fileviewer=file-view-default) with your package.json and correct any version mismatch.
* Install the following [plugins](#Plugins).
* Copy and paste [node_modules/socialcalc](https://bitbucket.org/aspiringappsteam/android-ionic3/src/056d52b9be6e105032ca7aae16613c0fb0add3b4/node_modules/socialcalc/?at=master) in your project .
* Run on browser `ionic serve`.
* Run on device `ionic cordova run android`

Note: If you are updating the package.json with the latest version, then you will have to delete node_modules and run `npm install` again. Please remove the node_modules/* folder except node_modules/socialcalc in this case.

## Plugins ##
--------------

* [Camera](https://ionicframework.com/docs/native/camera/): 
```
ionic cordova plugin add cordova-plugin-camera
npm install --save @ionic-native/camera
```

* [Email Composer](https://ionicframework.com/docs/native/email-composer/):
```
ionic cordova plugin add cordova-plugin-email
npm install --save @ionic-native/email-composer
```

* [In-app Browser](https://ionicframework.com/docs/native/in-app-browser/)
```
ionic cordova plugin add cordova-plugin-inappbrowser
npm install --save @ionic-native/in-app-browser
```

* [Printer](https://ionicframework.com/docs/native/printer/)
```
ionic cordova plugin add de.appplant.cordova.plugin.printer
npm install --save @ionic-native/printer
```

* [Social Sharing](https://ionicframework.com/docs/native/social-sharing/)
```
ionic cordova plugin add cordova-plugin-x-socialsharing
npm install --save @ionic-native/social-sharing
```

* [Dialogs](https://cordova.apache.org/docs/en/latest/reference/cordova-plugin-dialogs/)
```
cordova plugin add cordova-plugin-dialog
```
* [Network](https://ionicframework.com/docs/native/network/)
```
ionic cordova plugin add cordova-plugin-network-information
npm install --save @ionic-native/network
```
* [In App Purchase](https://ionicframework.com/docs/native/in-app-purchase/)
```
ionic cordova plugin add cordova-plugin-inapppurchase
npm install --save @ionic-native/in-app-purchase
```

## How to make apps from existing apps ##
------------
 
* App specific changes are to be done in [app-data.ts](https://bitbucket.org/aspiringappsteam/android-ionic3/src/056d52b9be6e105032ca7aae16613c0fb0add3b4/src/providers/app-data.ts?at=master&fileviewer=file-view-default). 
* Edit footers and msc under `DATA` key in [app-data.ts](https://bitbucket.org/aspiringappsteam/android-ionic3/src/056d52b9be6e105032ca7aae16613c0fb0add3b4/src/providers/app-data.ts?at=master&fileviewer=file-view-default). Change the msc and footers for the platform your are building the app. 
* package name in [config.xml](https://bitbucket.org/aspiringappsteam/android-ionic3/src/056d52b9be6e105032ca7aae16613c0fb0add3b4/config.xml?at=master&fileviewer=file-view-default)
* APP_NAME in app-data.ts
* LINK in app-data.ts

## Icons and Splash screens ##
-------------
#### Icons ####

* Copy icon.png(1024x1024) in the directory *resources/*
* Run `ionic cordova resources --icon`
* Build `ionic cordova build android` and test on the device

#### Splash screens ####

* Copy splash.png(2732x2732) in the directory *resources/*
* Change the appname and run ./icon-2.sh from the directory **/Users/manugupta/Desktop/macbook-air-9june/desktop/scripts_android/**
* Build `ionic cordova build android` and test on the device


## How to make a release apk ##
-------------
```
ionic cordova build android --release

jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore /Users/manugupta/Desktop/android-key/aspiring-release-key.keystore -storepass asp*inv1  platforms/android/build/outputs/apk/android-release-unsigned.apk aspiring_android_key

zipalign  -v 4 platforms/android/build/outputs/apk/android-release-unsigned.apk Check-release.apk
```


## Debugging ##
-------------
* For displaying console logs: `adb logcat | grep -i "console"`

## Whom do I talk to? ##
-------------
* Email: aspiringuserapps@gmail.com

#### [Description of features](./Features.md) ####
