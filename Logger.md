# ロギング・トレース機能
## ログ出力方法

ログをコンソールに出力する
```java
AMoAdLogger.getInstance().setEnabled(true);
```

SDKログをキャッチする
```java
AMoAdLogger.getInstance().setEnabled(true);
AMoAdLogger.getInstance().addAMoAdLoggerListener(new AMoAdLoggerListener() {
 @Override
    public void onLog(int level, String tag, String msg, Throwable throwable) {
        // ログをキャッチする
    }
});
```