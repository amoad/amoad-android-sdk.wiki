= ネイティブHTML広告 実装ガイド for Android

toc::[]

:numbered:
:sectnums:

== 広告を表示する

=== 実装の流れ

. 広告情報を取得する
[source,java]
InfeedAd.load(getApplicationContext(), SID, new InfeedAdLoadListener() {
                @Override
                public void onLoad(AdList adList, AdResult adResult) {
                    switch (adResult) {
                        case Success:
                            Log.d("TAG", "広告取得成功");
                            List<AdItem> ads = adList.getAdItemList();//広告リスト
                            int beginIndex = adList.getBeginIndex();//広告の開始位置
                            int interval = adList.getInterval();//次の広告との間隔
                            //TODO 広告を表示する
                            break;
                        case Empty:
                            Log.d("TAG", "空広告");
                            break;
                        case Failure:
                            //TODO 広告取得失敗
                            Log.d("TAG", "広告取得失敗");
                    }
                }
            });

== API詳細
=== InfeedAdクラス
==== setNetworkTimeoutMillis関数
ネットワーク通信の制限時間を設定する（デフォルトは15秒）。
[options="header"]
|===
|パラメタ名 |Type 2+|Value
|millis|int 2+|ミリ秒
|===

==== load関数
広告をロードする。
[options="header"]
|===
|パラメタ名 |Type 2+|Value
|sid |String 2+|管理画面から発行されるsidを設定してください
|listener|int 2+|ロードリスナー
|===

==== load関数
広告をロードする。
[options="header"]
|===
|パラメタ名 |Type 2+|Value
|sid |String 2+|管理画面から発行されるsidを設定してください
|listener|int 2+|ロードリスナー
|option|Map<String, Object> 2+|サーバーに渡す
|===
