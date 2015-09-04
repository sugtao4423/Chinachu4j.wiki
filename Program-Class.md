# Program.java
番組のデータクラス

## コンストラクタ  
コンストラクタでデータをセットします  
引数

型 | 名前 | 説明 | 備考
--- | --- | --- | ---
String | id | 番組ID
String | category | 番組のカテゴリー
String | title | 番組のタイトル
String | subTitle | 番組のサブタイトル
String | fullTitle | 番組のフルタイトル
String | detail | 番組の詳細
String | episode | 番組の話数 | たまにnが入るらしいのでString
long | start | 番組の開始時刻 | UNIX time (ミリ秒)
long | end | 番組の終了時刻 | UNIX time (ミリ秒)
int | seconds | 番組の長さ | 秒
String[] | flags | 番組のフラッグ | 例：字, 再
Channel | channel | 番組のチャンネル | 詳しくは[[Channnelクラス|Channel Class]]を参照

## メソッド
上の表の説明のものを返却します

* String getId()

* String getCategory()

* String getTitle()

* String getSubTitle()

* String getFullTitle()

* String getDetail()

* String getEpisode()

* long getStart()

* long getEnd()

* int getSeconds()

* String[] getFlags()

* Channel getChannel()