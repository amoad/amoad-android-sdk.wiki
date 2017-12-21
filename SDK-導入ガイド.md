## 対応バージョン
Android 4.0 ( API Level 14 ) 以降

## AMoAd SDK の追加
Project Navigator を開き、 Modules フォルダ以下のファイルをすべてコピーします。

1. `Modules/AMoAd.jar` を `project/module/lib/` にコピーしてください。
2. `Modules/images/` フォルダ以下の画像ファイルを `project/module/src/main/res/drawable-mdpi/` にコピーしてください。

![](Images/AndroidStudioAddSdk.png)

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
