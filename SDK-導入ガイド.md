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
    compile 'com.google.android.gms:play-services-ads:+'
}
```

## AndroidManifest.xml の設定
以下の permission を追加します。
```xml
<uses-permission android:name="android.permission.INTERNET" />
```
