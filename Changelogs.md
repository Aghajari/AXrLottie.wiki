**1.4.0 :**
- Updated to the latest version of rlottie (1 Oct, 2022)
- [#20](https://github.com/Aghajari/AXrLottie/issues/20) Fixed
- [#19](https://github.com/Aghajari/AXrLottie/issues/19) Fixed

**1.3.1 :**
- Loading native library on very old devices fixed (Hopefully) ([#15](https://github.com/Aghajari/AXrLottie/issues/15))
- [#16](https://github.com/Aghajari/AXrLottie/issues/16) Fixed

**1.2.0 :**
- Moved from JCenter to mavenCentral
- Synced with latest version of [rlottie](https://github.com/Samsung/rlottie)
- Some improvements & Bugs fixed

**1.1.0 :**
- New Optional library! [AXrLottieGlideDecoder](https://github.com/Aghajari/AXrLottie/wiki/AXrLottieGlideDecoder)
- SetDefaultOptions added to AXrLottie
- OnError,OnLoaded added to OnLottieLoaderListener

**1.0.6 :**
- [DynamicProperties](https://github.com/Aghajari/AXrLottie#dynamicproperties) added to AXrLottieProperty!
- Some improvements & Bugs fixed

**1.0.5 :**
- FileExtension supports Local files now.
- GZipFileExtension added.

**1.0.4 :**
- Updated to the latest version of [rlottie](https://github.com/Samsung/rlottie) (Fix crash when path animation data is empty)
- LoadFromURL Bug fixed.
- Supportage for NetworkFetcher and FileExtension added.
- [OkHttpNetworkFetcher](https://github.com/Aghajari/AXrLottie/blob/master/app/src/main/java/com/aghajari/sample/axrlottie/OkHttpNetworkFetcher.java) (based on [OkHttp](https://square.github.io/okhttp/)) added to project.
- Cache system updated.

**1.0.2 :**
- Updated to the latest version of [rlottie](https://github.com/Samsung/rlottie)
- [AXrLottieMarker](https://github.com/Aghajari/AXrLottie#markers) added.
- StrokeColor added to AXrLottieProperty.
- configureModelCacheSize added to AXrLottie. (Method)
- Now AXrLottieLayerInfo contains the type of layer.
- Speed, RepeatMode(RESTART,REVERSE), AutoRepeatCount, CustomStartFrame, Marker added to AXrLottieDrawable.
- onRepeat, onStart, onStop, onRecycle added to listener.
- Some improvements & Bugs fixed