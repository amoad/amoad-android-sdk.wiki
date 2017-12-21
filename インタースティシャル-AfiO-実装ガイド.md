## はじめに

### AMoAd SDK の導入
[SDK 導入ガイド](SDK-導入ガイド) に従い、プロジェクトに SDK を追加してください。

### 関連ライブラリの追加
build.gradle の dependencies に下記ライブラリを追加します。

```gradle
dependencies {
    compile 'com.android.support:appcompat-v7:+'
    compile 'com.android.support.constraint:constraint-layout:+'
}
```

### AndroidManifest.xml の設定
以下の Activity を追加します。

```xml
<activity android:name="com.amoad.AMoAdInterstitialVideoActivity"/>
```

## 広告を表示する
初めに、 AMoAdInterstitialVideo クラスのインスタンスを取得します。

```java
AMoAdInterstitialVideo mAMoAdInterstitialVideo = AMoAdInterstitialVideo.sharedInstance(context, sid, tag);
```

| 変数名 | 型 | 説明 |
| :-: | :-: | --- |
| sid | String | 管理画面で広告枠を作成したときに発行される ID |
| tag | String | 同一 SID で複数の広告を表示するための任意の識別 ID |


取得したインスタンスを使用して、広告をロードします。

```java
mAMoAdInterstitialVideo.load(context);
```

広告のロードが完了したことを確認し、広告を表示します。

```java
if (mAMoAdInterstitialVideo.isLoaded()) {
    mAMoAdInterstitialVideo.show(context);
}
```

## 通知を受ける
取得したインスタンスにリスナを設定すると、イベントの通知を受けることができます。

```java
mAMoAdInterstitialVideo.setListener(new AMoAdInterstitialVideo.Listener() {
    @Override
    public void onLoad(AMoAdInterstitialVideo amoadInterstitialVideo, AdResult result) {
        // 広告のロードが完了した
    }

    @Override
    public void onStart(AMoAdInterstitialVideo amoadInterstitialVideo) {
        // 動画の再生を開始した
    }

    @Override
    public void onComplete(AMoAdInterstitialVideo amoadInterstitialVideo) {
        // 動画を最後まで再生完了した
    }

    @Override
    public void onFailed(AMoAdInterstitialVideo amoadInterstitialVideo) {
        // 動画の再生に失敗した
    }

    @Override
    public void onShown(AMoAdInterstitialVideo amoadInterstitialVideo) {
        // 広告を表示した
    }

    @Override
    public void onDismissed(AMoAdInterstitialVideo amoadInterstitialVideo) {
        // 広告を閉じた
    }

    @Override
    public void onClick(AMoAdInterstitialVideo amoadInterstitialVideo) {
        // 広告がクリックされた
    }
});
```

## オプション設定

### 広告キャンセルの許可設定
動画の再生中に、ユーザが × ボタンをタップして広告を閉じることを許可するかを設定します。
初期設定は、広告を閉じることを許可します。

```java
mAMoAdInterstitialVideo.setCancellable(true);
```

## Kotlin での実装例
AMoAdInterstitialVideo クラスのインスタンスを取得します。

```kotlin
val amoadInterstitialVideo = AMoAdInterstitialVideo.sharedInstance(context, sid, tag)
```


取得したインスタンスを使用して、広告をロードします。

```kotlin
amoadInterstitialVideo.load(context)
```

広告のロードが完了したことを確認し、広告を表示します。

```kotlin
if (amoadInterstitialVideo.isLoaded) {
    amoadInterstitialVideo.show(context)
}
```

取得したインスタンスにリスナを設定して、イベントの通知を受けます。

```kotlin
amoadInterstitialVideo.setListener(object : AMoAdInterstitialVideo.Listener {
    override fun onLoad(amoadInterstitialVideo: AMoAdInterstitialVideo?, result: AdResult?) {
        // 広告のロードが完了した
    }

    override fun onStart(amoadInterstitialVideo: AMoAdInterstitialVideo?) {
        // 動画の再生を開始した
    }

    override fun onComplete(amoadInterstitialVideo: AMoAdInterstitialVideo?) {
        // 動画を最後まで再生完了した
    }

    override fun onFailed(amoadInterstitialVideo: AMoAdInterstitialVideo?) {
        // 動画の再生に失敗した
    }

    override fun onShown(amoadInterstitialVideo: AMoAdInterstitialVideo?) {
        // 広告を表示した
    }

    override fun onDismissed(amoadInterstitialVideo: AMoAdInterstitialVideo?) {
        // 広告を閉じた
    }

    override fun onClick(amoadInterstitialVideo: AMoAdInterstitialVideo?) {
        // 広告がクリックされた
    }
})
```

動画の再生中に、ユーザが × ボタンをタップして広告を閉じることを許可するかを設定します。

```kotlin
amoadInterstitialVideo.isCancellable = true
```
