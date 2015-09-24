# Channel.java
チャンネルのデータクラス

## コンストラクタ
コンストラクタでデータをセットします  
引数

型 | 名前 | 説明 | 備考
--- | --- | --- | ---
int | n | わからない |
String | type | 放送波のタイプ | 例：GRやBSなど
String | channel | 物理チャンネル | 例：27、CS16
String | name | 放送局名 | 例：ＮＨＫ総合１・東京
String | id | 放送局のID（？） | 例：GR_1024
int | sid | sidってなんなの？ |

## メソッド
上記のものを返却します

* int getN()

* String getType()

* String getChannel()

* String getName()

* String getId()

* int getSid()