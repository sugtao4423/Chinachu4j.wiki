# Chinachu4j
メソッドが増えてきてREADME.mdだと読みづらいのでWikiを作成しました

#### コンストラクタ
```Java
String address = "https://hogehoge:10772/";
String username = "hoge";
String password = "anoano";

Chinachu4j chinachu = new Chinachu4j(address, username, password);
```

## [[Methods|Methods]]
* [[GET|Methods#get]]
	* [[全チャンネルの番組表の取得|Methods#全チャンネルの番組表の取得]]
	* [[全チャンネルから番組検索|Methods#全チャンネルから番組検索]]
	* [[各チャンネルの番組表の取得|Methods#各チャンネルの番組表の取得]]
	* [[局リストの取得|Methods#局リストの取得]]
	* [[予約済みリストの取得|Methods#予約済みリストの取得]]
	* [[録画中のリストの取得|Methods#録画中のリストの取得]]
	* [[録画中のキャプチャの取得（Base64）|Methods#録画中のキャプチャの取得base64]]
	* [[録画済みのリストの取得|Methods#録画済みのリストの取得]]
	* [[録画済みのキャプチャの取得（Base64）|Methods#録画済みのキャプチャの取得base64]]
	* [[録画中のストリーミング再生|Methods#録画中のストリーミング再生]]
	* [[録画中のストリーミング再生（エンコード有り）|Methods#録画中のストリーミング再生エンコード有り]]
	* [[録画済みのストリーミング再生|Methods#録画済みのストリーミング再生]]
	* [[録画済みのストリーミング再生（エンコード有り）|Methods#録画済みのストリーミング再生エンコード有り]]
	* [[ルールの取得|Methods#ルールの取得]]
	* [[エンコードパラメータ|Methods#エンコードパラメータ]]
* [[PUT|Methods#put]]
	* [[予約の追加|Methods#予約の追加]]
	* [[録画済みリストのクリーンアップ|Methods#録画済みリストのクリーンアップ]]
* [[DELETE|Methods#delete]]
	* [[予約の削除|Methods#予約の削除]]
	* [[ルールの削除|Methods#ルールの削除]]
	* [[録画済みファイルの削除|Methods#録画済みファイルの削除]]

## データクラス
* [[Program.java|Program Class]]  
番組のデータクラス

* [[Channel.java|Channel Class]]  
チャンネルのデータクラス

* [[Reserve.java|Reserve Class]]  
予約のデータクラス

* [[Recorded.java|Recorded Class]]  
録画済みのデータクラス

* [[Tuner.java|Tuner Class]]  
チューナーのデータクラス

* [[Rule.java|Rule Class]]  
ルールのデータクラス

* [[ChinachuResponse.java|ChinachuResponse Class]]  
Chinachuからのレスポンスのデータクラス