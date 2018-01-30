We already have an example of Corona Demo Application at GitHub and you can simply use it for your app. For that, clone [this project](https://github.com/pubnative/pubnative-corona-sdk/tree/master/demo/ios) and put it into your Corona iOS app folder:

```shell
<YOUR_CORONA_APP_PROJECT>/ios/
```

If you do not want to get the whole example application, you can simply get the contents of the **PluginBanner** folder and add it to your Plugin Project. **_(Be sure to check the “Copy items into destination group’s folder” option.)_**

## Usage

Now you can include plugin into Lua by

```shell
local banner = require( "plugin.pubnative.banner")
```

This will allow you use plugin inside of Lua code.

### Main Methods

The Corona iOS Plugin Banner has **3 main methods**:

**1.** 
```shell
load("<APP_TOKEN>", "<PLACEMENT>", listener)
```
Loads Banner data in the background. **`listener`** is a function which called from Banner when it's loaded.

**2.** 
```shell
show(bannerPosition)
```
Method for showing the banner on the screen. **`bannerPosition`** is the desired position for the banner (Top or Bottom).

**3.** 
```shell
hide()
```
Method for hiding the banner from the screen.

### Helper Methods

The Corona iOS Plugin Banner has **2 helper methods**, which should be called before `show(bannerPosition)~. Both of these methods are optional:

**1.** 
```shell
setImpressionListener(listener)
```
If you want to know when impression for the banner will be detected, you can use this method. **`listener`** - is a function, which will be called from Banner Plugin.

**2.** 
```shell
setClickListener(listener)
```
If you want to know when click for the banner will be detected, you can use this method. **`listener`** - is a function, which will be called from Banner Plugin.

***
**[<- Corona Native Plugin Integration](https://github.com/pubnative/pubnative-corona-sdk/wiki/Corona-Native-Plugin-Integration)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Corona iOS Plugin Interstitial Integration](https://github.com/pubnative/pubnative-corona-sdk/wiki/Corona-iOS-Plugin-Interstitial-Integration)**