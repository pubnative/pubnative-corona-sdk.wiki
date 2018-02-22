[Download](https://github.com/pubnative/pubnative-ios-sdk/releases) and install the PubNative iOS SDK as described in [here](https://github.com/pubnative/pubnative-ios-sdk/wiki/Install-PubNative-iOS-SDK).

# Installation of Banner plugin

## Download JAR file

You can download already prepared JAR file, which contain plugin classes inside, from the following links:

*[Banner](https://github.com/pubnative/pubnative-corona-sdk/tree/master/banner/plugins/2017.3115/android).
*[Interstitial](https://github.com/pubnative/pubnative-corona-sdk/tree/master/interstitial/plugins/2017.3115/android)

## Clone modules from GitHub

If you don't want to use JAR files, we already have example of Corona Application at GitHub and you can simply use it for your app. For this clone project from here](https://github.com/pubnative/pubnative-corona-sdk/tree/master/demo/android) and put it into your Corona Android app folder:

``` text
<YOUR_CORONA_APP_PROJECT>/android/
```

**Note:** If you already have a fully functional Android app, better clone our app to separated folder and import the banner or interstitial module from it.

## Add JAR to the Android project

If you are using JAR file, copy it file to `libs` folder inside of Corona android project:

``` text
<YOUR_CORONA_APP_PROJECT>/android/app/libs
```

and add the following line into your gradle build file:

``` groovy
compile fileTree(include: ['*.jar'], dir: 'libs')
```

## Include JAR dependencies

Add the Plugin dependencies into your Corona Android gradle file: 

``` groovy
compile 'net.pubnative:player:2.0.1'
compile 'com.google.code.gson:gson:2.8.1'
compile 'net.pubnative:url_driller:1.3.4'
```


***
**[<- Requirements for Android Plugin](https://github.com/pubnative/pubnative-corona-sdk/wiki/Requirements-for-Android-Plugin)**