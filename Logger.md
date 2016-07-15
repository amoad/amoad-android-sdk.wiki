# ロギング・トレース機能
## ログ出力方法

ログをコンソールに出力する
```java
import com.amoad.AMoAdLogger;
...
AMoAdLogger.getInstance().setEnabled(true);
```

SDKログをキャッチする
```java
import com.amoad.AMoAdLogger;
...
AMoAdLogger.getInstance().setEnabled(true);
AMoAdLogger.getInstance().addAMoAdLoggerListener(new AMoAdLoggerListener() {
 @Override
    public void onLog(int level, String tag, String msg, Throwable throwable) {
        // ログをキャッチする
    }
});
```