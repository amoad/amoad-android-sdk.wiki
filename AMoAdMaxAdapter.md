# AMoAd AppLovin MAX メディエーション Android SDK MREC・Rewarded・Interstitial広告 導入仕様書

## はじめに

「AppLovin MAX(以下MAX) メディエーション」の機能を使用してAMoAdの広告を表示することができます。</br>
MAXの実装手順に従い、MREC、RewardedまたはInterstitial広告を導入済みである必要があります。</br>
開発環境にAndroid Studioを使用することを前提とします。<br>
※AMoAdより発行された広告の種類とMAXのAdTypeが異ならないように設定して下さい。
| AMoAd | MAX |
| :--- | :--- |
| インライン広告 300x250 | MREC |
| インタースティシャル AfiO  | Rewarded or Interstitial |

### 対応バージョン

- Android Studio Giraffe 以上
- Android 4.1 以上
- AMoAd SDK 5.2.26 以上
- AppLovin MAX SDK 11.11.0 以上

**※ AppLovin MAX SDK 13以上を使用する場合AMoAdMaxAdapter1.1.0以上を使用する必要がございます。**

### 確認SDKバージョン

- AMoAd SDK 5.2.26
- AppLovin MAX SDK 12.1.0

### 導入の流れ

1. AMoAd SDKを導入します</br>
↓
1. MAXメディエーション用SDKを追加します</br>
↓
1. MAXの配信設定を行います

## 1. AMoAd SDKを導入する

AMoAd SDKの導入方法は、[SDK 導入ガイド](https://github.com/amoad/amoad-android-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)をご確認ください。

## 2. MAXメディエーション用アダプタを導入する


1. アプリレベルのbuild.gradleファイルを開き、repositoriesに以下を追加してください。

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
      implementation 'com.amoad:amoad-max-adapter:+'
    }
    ```

## 3. MAXの配信設定を行う

1. 左メニューのMAX Mediationより`Networks`を選択します
1. 最下部の`Click here to add a Custom Network`をクリックします

1. `Network Type`は`SDK`を選択、Custom Network Nameはユニークな名前を入力(AMoAd等)、`Android/Fire OS Adapter Class Name`は`com.amoad.amoadmaxadapter.AMoAdMediationAdapter`を入力、そしてSaveボタンをクリックし設定を完了します

    <img width="715" alt="MAXMediation-CreateCustomNetwork" src="https://github.com/amoad/amoad-android-sdk/assets/104749603/2514290c-1feb-4067-bf15-1d49ae1114fe">

1. 続いて左メニューのMAX Mediationより`Ad Units`を選択します
1. 新規にAd Unitを作成する場合は`Create Ad Unit`ボタンを、既存のAd Unitを編集する場合はAd Unit名をクリックします
1. `Name`はユニークな名前を入力(amoad-mrec-android等)、`Platform`は`Android`を選択後下部にアプリのpackage nameを入力、`Ad Type`は`MREC`、`Rewarded`または`Interstitial`を選択、Default Waterfallの`Custom Networks`にて上記で作成したCustom Networkをクリックします
1. `Status`をONにし、`Placement ID`は`sid`を入力、`Custom Parameters`は以下を参考にJSON文字列を入力、`CPM Price`及び`Country Targeting`はアプリに合わせて設定します
  
  <img width="1031" alt="MAXMediation-CustomNetworkSetting" src="https://github.com/amoad/amoad-android-sdk/assets/104749603/57c66b6f-0e8d-4678-9ad6-8fc2fbdeb467">

    MREC Custom Parametersオプション
    - "rotate_transition": 広告ローテーション時のトランジション
        - "none": なし（デフォルト）
        - "curl_up": 巻き上げ
        - "curl_down": 巻き下げ
        - "flip_from_left": 左フリップ
        - "flip_from_right": 右フリップ
    - "click_transition": 広告クリック時のトランジション
        - "none": なし（デフォルト）
        - "jump": ジャンプ

    Rewarded,Interstitial Custom Parametersオプション
    - "tag": 同一SIDで複数の広告を表示するための任意の識別IDの文字列
    - "is_cancellable": 広告キャンセルの許可設定
        - "true": 許可 (**※デフォルト値**)
        - "false": 不許可
    - **reward_type**: リワード付与タイミング(v1.1.3以上)
        - **completed**  動画再生完了後 (**※デフォルト値**)
        - **completed_and_close** 動画再生完了している かつ 広告を閉じられたタイミング 

1. `Direct Sold Campaigns`、`Frequency Capping`、`Bid Floor`はアプリに合わせて設定しSaveボタンをクリックし設定を完了します

# サンプル

- 導入検証する際、記載のsidをお使いください。

**Mrec**

- sid: `62056d310111552c109a15499bdc14ecc115433b58ba1c470dd8d65d7e203aaf`
<img width="378" alt="スクリーンショット 2024-06-07 18 12 56" src="https://github.com/amoad/amoad-android-sdk/assets/104749603/17eba3a9-9b62-4c24-8a87-7e6371e3c8bd">


**Rewarded,Interstitial**
- sid: `62056d310111552c109a15499bdc14ec9dafa90eb12eb01a1813514d3d22262a` 


https://github.com/amoad/amoad-android-sdk/assets/104749603/042ce05f-e689-4990-a9eb-808ff93b6b6b

