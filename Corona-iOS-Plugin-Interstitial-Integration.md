We already have an example of Corona Application at GitHub and you can simply use it for your app. For that, clone [this project](https://github.com/pubnative/pubnative-corona-sdk/tree/master/demo/ios) and put it into your Corona iOS app folder:

```shell
<YOUR_CORONA_APP_PROJECT>/ios/
```

If you do not want to get the whole example application, you can simply get the contents of the **PluginInterstitial** folder and add it to your Plugin Project. **_(Be sure to check the “Copy items into destination group’s folder” option.)_**

## Usage

Now you can include plugin into Lua by

```shell
local interstitial = require( "plugin.pubnative.interstitial")
```

This will allow you use plugin inside of Lua code.

### Main Methods

The Corona iOS Plugin Interstitial has **3 main methods**:

**1.** 
```shell
load("<APP_TOKEN>", "<PLACEMENT>", listener)
```
Method for loading the Interstitial data in the background. **`listener`** this is a function which called from Interstitial when it's loaded.

**2.** 
```shell
show()
```
Method for showing the Interstitial on the screen. 

**3.** 
```shell
hide()
```
Method for hiding the Interstitial from the screen. Normally, Interstitial will hide automatically after click on it.

### Helper Methods

The Corona iOS Plugin Banner has **4 helper methods** also which should be called before `show()~. All of these methods are optional:

**1.** 
```shell
setShowListener(listener)
```
If you want to know when the Interstitial has shown, you can use this method. **`listener`** - function, which will be called from Interstitial Plugin.

**2.** 
```shell
setHideListener(listener)
```
If you want to know when the Interstitial hidden, you can use this method. **`listener`** - function, which will be called from Interstitial Plugin.

**3.** 
```shell
setImpressionListener(listener)
```
If you want to know when impression for the Interstitial will be detected, you can use this method. **`listener`** - function, which will be called from Interstitial Plugin.

**4.** 
```shell
setClickListener(listener)
```
If you want to know when click for the Interstitial will be detected, you can use this method. **`listener`** - function, which will be called from Interstitial Plugin.

***
**[<- Corona Native Plugin Integration](https://github.com/pubnative/pubnative-corona-sdk/wiki/Corona-Native-Plugin-Integration)**