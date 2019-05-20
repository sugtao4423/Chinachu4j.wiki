# Reserve.java
予約のデータクラス

## コンストラクタ
コンストラクタでデータをセットします  
引数

型 | 名前 | 説明 | 備考
--- | --- | --- | ---
Program | program | 番組のデータクラス | [[Programクラス\|Program Class]]を参照
boolean | isManualReserved | 手動で設定したか
boolean | isConflict
String | recordedFormat | 録画ファイル名フォーマット
boolean | isSkip | 自動予約をスキップするか

## メソッド
上記のものを返却します

* Program getProgram()

* boolean getIsManualReserved()

* boolean getIsConflict()

* String getRecordedFormat()

* boolean getIsSkip()