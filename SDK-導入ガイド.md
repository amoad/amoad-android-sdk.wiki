## 対応バージョン
Android 4.0 ( API Level 14 ) 以降

AndroidX（広告を表示するViewはAndroidXのものをご使用ください）

## AMoAd SDK の追加
Gradleを利用してインストールする場合は build.gradle に以下の記述を追加してください。
```
repositories {
  ・・・
  maven {
    url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/'
  }
}
```
```
dependencies {
  ・・・
  implementation 'com.amoad:amoad-sdk:+'
  implementation 'androidx.localbroadcastmanager:localbroadcastmanager:1.1.0'
  implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
}
```

手動でインストールする場合は、Project Navigator を開き、 Modules フォルダ以下のファイルをすべてコピーします。

1. `Modules/AMoAd.aar` を `project/module/libs/` にコピーしてください。
2. build.gradle に以下の記述を追加してください。
```
repositories {
  ・・・
  flatDir{
      dirs 'libs'
  }
}
```
```
dependencies {
  ・・・
  implementation (name:'AMoAd', ext:'aar')
}
```

<!-- ![](Images/AndroidStudioAddSdk.png) -->

## 関連ライブラリの追加
build.gradle の dependencies に下記ライブラリを追加します。

```gradle
dependencies {
    implementation 'com.google.android.gms:play-services-ads-identifier:18.0.1'
}
```

## AndroidManifest.xml の設定
以下の permission を追加します。
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### Android 12 (API 31) 以降を対象とする場合
以下のIDFAを使用するため permission を追加します。
```xml
<uses-permission android:name="com.google.android.gms.permission.AD_ID"/>
```

### ProGuardをご使用されている場合

- ProGuardをご使用される際は、ProGuardルールファイルに下記設定を追加して下さい

```
-keep public class com.amoad.** { public *; }
```