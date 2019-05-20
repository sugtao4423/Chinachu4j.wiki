# Rule.java
ルールのデータクラス

## コンストラクタ
コンストラクタでデータをセットします  
引数

型 | 名前 | 説明 | 備考
--- | --- | --- | ---
String[] | types | 放送波 | 例：GR, BS
String[] | categories | ジャンル | 例：anime
String[] | channels | 対象チャンネル | 例：GR_23608, BS_211
String[] | ignoreChannels | 無視チャンネル
String[] | reserveFlags | 対象フラグ | 例：新, 終
String[] | ignoreFlags | 無視フラグ | 例：再
int | start | 何時から | ふつう0
int | end | 何時まで | ふつう24
int | min | 最短長さ(秒)
int | max | 最長長さ(秒)
String[] | reserveTitles | 対象タイトル
String[] | ignoreTitles | 無視タイトル
String[] | reserveDescriptions | 対象説明文
String[] | ignoreDescriptions | 無視説明文
String | recordedFormat | 録画ファイル名フォーマット
boolean | isDisabled | ルールが有効か無効か | 注意: 無効の場合true

## メソッド
上記のものを返却します

データがなかった場合

型 | ない場合
--- | ---
String | null, "", "null"
String[] | String\[0\]
int | -1

* String[] getTypes()

* String[] getCategories()

* String[] getChannels()

* String[] getIgnoreChannels()

* String[] getReserveFlags()

* String[] getIgnoreFlags()

* int getStart()

* int getEnd()

* int getMin()

* int getMax()

* String[] getReserveTitles()

* String[] getIgnoreTitles()

* String[] getReserveDescriptions()

* String[] getIgnoreDescriptions()

* String getRecordedFormat()

* boolean getIsDisabled()