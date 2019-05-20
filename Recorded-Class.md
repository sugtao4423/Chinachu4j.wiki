# Recorded.java
録画済みのデータクラス

## コンストラクタ
コンストラクタでデータをセットします  
引数

型 | 名前 | 説明 | 備考
--- | --- | --- | ---
Program | program | 番組のデータクラス | [[Programクラス\|Program Class]]を参照
boolean | isManualReserved | 手動で予約されたものか
boolean | isConflict
String | recordedFormat | 録画ファイル名フォーマット
boolean | isSigTerm
Tuner | tuner | チューナーのデータクラス | [[Tunerクラス\|Tuner Class]]を参照
String | recorded | 録画済みのデータパス
String | command | 録画コマンド

## メソッド
上記のものを返却します

* Program getProgram()

* boolean getIsManualReserved()

* boolean getIsConflict()

* String getRecordedFormat()

* boolean getIsSigTerm()

* Tuner getTuner()

* String getRecorded()

* String getCommand()