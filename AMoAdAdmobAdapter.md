# AMoAd AdMob メディエーション Android SDK バナー／リワード／リワードインタースティシャル 広告 導入仕様書

## はじめに

「AdMob メディエーション」の機能を使用してAMoAdの広告を表示することができます。</br>
AdMobの実装手順に従い、バナー、リワードまたはリワードインタースティシャル広告を導入済みである必要があります。</br>
開発環境にAndroid Studioを使用することを前提とします。<br>
※AMoAdより発行された広告の種類とAdMobの広告フォーマットが異ならないように設定して下さい。
| AMoAd | AdMob |
| :--- | :--- |
| バナー広告 320x50／300x250 | バナー |
| インタースティシャル AfiO | リワード／リワードインタースティシャル |

### 対応バージョン

- Android Studio Giraffe 以上
- Android 4.4 以上（GMA Next-Gen SDK を使用する場合は Android 7.0 以上）
- AMoAd SDK 5.2.26 以上
- 次のいずれか（AMoAdAdMobAdapter 2.0.0 以上）
    - Google Mobile Ads SDK 22.0.0 以上
    - GMA Next-Gen SDK 1.5.0 以上

### 確認SDKバージョン

- AMoAd SDK 5.2.32
- Google Mobile Ads SDK 22.0.0
- GMA Next-Gen SDK 1.5.0

### 導入の流れ

1. AMoAd SDKを導入します</br>
↓
1. AdMobメディエーション用SDKを追加します</br>
↓
1. AdMobの配信設定を行います

## 1. AMoAd SDKを導入する

AMoAd SDKの導入方法は、[SDK 導入ガイド](https://github.com/amoad/amoad-android-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)をご確認ください。

## 2. AdMobメディエーション用アダプタを導入する

### Gradleを使用して導入する場合。

1. トップレベルのbuild.gradleファイルを開き、repositoriesに以下を追加してください。

    ```
    repositories {
      ・・・
      maven {
        url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/'
      }
    }
    ```

1. アプリレベルのbuild.gradleファイルを開き、dependenciesに以下を追加してください。

    ```
    dependencies {
      ・・・
      implementation 'com.amoad:amoad-sdk:+'
      implementation 'com.amoad:amoad-admob-adapter:+'
    }
    ```

### 手動で導入する場合。

1. [こちら](https://github.com/amoad/amoad-android-sdk/tree/master/Modules)より`AMoAdAdMobAdapter.aar`をダウンロードして、`libs/`フォルダにコピーしてください。

1. アプリレベルのbuild.gradleファイルを開き、repositoriesに以下を追加してください。

    ```
    repositories {
      ・・・
      flatDir{
        dirs 'libs'
      }
    }
    ```

1. アプリレベルのbuild.gradleファイルを開き、dependenciesに以下を追加してください。

    ```
    dependencies {
      ・・・
      implementation (name:'AMoAdAdMobAdapter', ext:'aar')
    }
    ```

### GMA Next-Gen SDK を使用する場合

AMoAdAdMobAdapter 2.0.0 以上は GMA Next-Gen SDK に対応しています。アダプタの導入手順は上記と同じです。</br>
GMA Next-Gen SDK の[メディエーションの設定手順](https://developers.google.com/admob/android/next-gen/mediation)に従い、アプリレベルの build.gradle ファイルで Google Mobile Ads SDK を依存関係から除外してください。

```
configurations.configureEach {
  exclude group: "com.google.android.gms", module: "play-services-ads"
  exclude group: "com.google.android.gms", module: "play-services-ads-lite"
}
```

## 3. AdMobの配信設定を行う

1. 「メディエーション」を選択し、メディエーショングループを作成します
1. ウォーターフォールから「カスタム イベントを追加」を選択します
    
    <img width="1196" alt="AdMobMediation-waterfall" src="https://github.com/amoad/amoad-android-sdk/assets/104749603/13b9d37f-2196-4d80-8fe9-1f8e55684feb">

1. カスタムイベントのラベル(任意のラベル名を指定下さい)とeCPMを入力します
    
    <img width="561" alt="AdMobMediation-custom-event" src="https://github.com/amoad/amoad-android-sdk/assets/104749603/de98cab8-eae2-489c-84e5-a48369356093">

1. マッピング名(省略可)とClass NameとParameterを入力します(値は以下を参考)
   
    <img width="766" alt="AdMobMediation-adunit-mapping" src="https://github.com/amoad/amoad-android-sdk/assets/104749603/37349337-00f6-467a-af18-441088d81107">


    Class Name: `com.amoad.amoadadmobadapter.AMoAdAdapter`

    バナー Parameterオプションを含めてJSON形式で指定してください
    - "sid": `sid`を入力
    - "rotate_transition": 広告ローテーション時のトランジション
        - "none": なし（デフォルト）
        - "curl_up": 巻き上げ
        - "curl_down": 巻き下げ
        - "flip_from_left": 左フリップ
        - "flip_from_right": 右フリップ
    - "click_transition": 広告クリック時のトランジション
        - "none": なし（デフォルト）
        - "jump": ジャンプ

    リワード／リワードインタースティシャル Parameterオプションを含めてJSON形式で指定してください
    - "sid": `sid`を入力
    - "tag": 同一SIDで複数の広告を表示するための任意の識別IDの文字列
    - "is_cancellable": 広告キャンセルの許可設定
        - "true": 許可
        - "false": 不許可

1. 完了ボタンをクリックして設定を完了後保存ボタンをクリックしてメディエーション グループの編集を完了します

# サンプル

- 導入検証する際、記載のsidをお使いください。

**バナー320x50**
- sid: `62056d310111552c109a15499bdc14ec0d224a872d91f30de10b16a0290effe1`
![amoadsample320x50](https://github.com/amoad/amoad-ios-admob-adapter/assets/104749603/29662eee-c720-4f20-a333-b62d713abcc9)


**バナー300x250**

- sid: `62056d310111552c109a15499bdc14ecc115433b58ba1c470dd8d65d7e203aaf`
![amoadsample300x250](https://github.com/amoad/amoad-ios-admob-adapter/assets/104749603/c729ef76-bad3-4721-aa77-9c832a6ca34f)


**Rewarded**

- sid: `62056d310111552c109a15499bdc14ec9dafa90eb12eb01a1813514d3d22262a` 

https://github.com/amoad/amoad-ios-admob-adapter/assets/104749603/8c254889-487e-4604-a856-adfda03936e7

