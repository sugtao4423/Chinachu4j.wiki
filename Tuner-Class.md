# Tuner.java
チューナーのデータクラス

## コンストラクタ
コンストラクタでデータをセットします  
引数

型 | 名前 | 説明 | 備考
--- | --- | --- | ---
String | name | | 例：PT3-T1
String | isScrambling
String[] | types | 放送波 | 例：GR, BS
String | command | 録画コマンド
int | n | | pt3video0の0、pt3video1の1

## メソッド
上記のものを返却します

* String getName()

* boolean getIsScrambling()

* String[] getTypes()

* String getCommand()

* int getN()