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
String[] | ignore_channels | 無視チャンネル
String[] | reserve_flags | 対象フラグ | 例：新, 終
String[] | ignore_flags | 無視フラグ | 例：再
int | start | 何時から | ふつう0
int | end | 何時まで | ふつう24
int | min | 最短長さ(秒)
int | max | 最長長さ(秒)
String[] | reserve_titles | 対象タイトル
String[] | ignore_titles | 無視タイトル
String[] | reserve_descriptions | 対象説明文
String[] | ignore_descriptions | 無視説明文
String | recorded_format | 録画ファイル名フォーマット
boolean | isDisabled | ルールが有効か無効か | 注意：無効の場合true

## メソッド
上記のものを返却します

データがなかった場合

型 | ない場合
--- | ---
String | null
String[] | String\[0\]
int | -1

* String[] getTypes()

* String[] getCategories()

* String[] getChannels()

* String[] getIgnore_channels()

* String[] getReserve_flags()

* String[] getIgnore_flags()

* int getStart()

* int getEnd()

* int getMin()

* int getMax()

* String[] getReserve_titles()

* String[] getIgnore_titles()

* String[] getReserve_descriptions()

* String[] getIgnore_descriptions()

* String getRecorded_format()

* boolean getIsDisabled()