# 目次
* [GET](#get)
	* [全チャンネルの番組表の取得](#全チャンネルの番組表の取得)
	* [全チャンネルから番組検索](#全チャンネルから番組検索)
	* [各チャンネルの番組表の取得](#各チャンネルの番組表の取得)
	* [局リストの取得](#局リストの取得)
	* [予約済みリストの取得](#予約済みリストの取得)
	* [録画中のリストの取得](#録画中のリストの取得)
	* [録画中のキャプチャの取得（Base64）](#録画中のキャプチャの取得base64)
	* [録画済みのリストの取得](#録画済みのリストの取得)
	* [録画済みのキャプチャの取得（Base64）](#録画済みのキャプチャの取得base64)
	* [録画中のストリーミング再生](#録画中のストリーミング再生)
	* [録画中のストリーミング再生（エンコード有り）](#録画中のストリーミング再生エンコード有り)
	* [録画済みのストリーミング再生](#録画済みのストリーミング再生)
	* [録画済みのストリーミング再生（エンコード有り）](#録画済みのストリーミング再生エンコード有り)
	* [ルールの取得](#ルールの取得)
	* [エンコードパラメータ](#エンコードパラメータ)
* [PUT](#put)
	* [予約の追加](#予約の追加)
	* [自動予約のスキップ](#自動予約のスキップ)
	* [自動予約のスキップ解除](#自動予約のスキップ解除)
	* [録画済みリストのクリーンアップ](#録画済みリストのクリーンアップ)
* [DELETE](#delete)
	* [予約の削除](#予約の削除)
	* [ルールの削除](#ルールの削除)
	* [録画済みファイルの削除](#録画済みファイルの削除)

# GET
### 全チャンネルの番組表の取得
`Program[] getAllSchedule()`

### 全チャンネルから番組検索
`Program[] searchProgram(String query)`

`query`: 番組のフルタイトルに含まれる文字列

### 各チャンネルの番組表の取得
`Program[] getChannelSchedule(String channelId)`

`channelId`: 放送局のID

### 局リストの取得
`String[] getChannelList()`

局のリストをString配列で返却  
ex. `String[0]`: ＮＨＫ総合１・東京,GR_1024

### 予約済みリストの取得
`Reserve[] getReserves()`

### 録画中のリストの取得
`Program[] getRecording()`

### 録画中のキャプチャの取得（Base64）
`String getRecordingImage(String id, String size)`

Base64エンコードされたStringを返却  
`id`: 番組ID  
`size`: 画像サイズ  
size null: 320x180

### 録画済みのリストの取得
`Recorded[] getRecorded()`

### 録画済みのキャプチャの取得（Base64）
`String getRecordedImage(String id, int pos, String size)`

Base64エンコードされたStringを返却  
`id`: 番組ID  
`pos`: ポジション（秒数）  
pos -1: 7  
`size`: 画像サイズ  
size null: 320x180

### 録画中のストリーミング再生
`String getNonEncRecordingMovie(String programId)`

URLを返却  
`programId`: 番組ID

### 録画中のストリーミング再生（エンコード有り）
`String getEncRecordingMovie(String programId, String type, String[] params)`

URLを返却  
`programId`: 番組ID  
`type`: m2ts, f4v, flv, webm, asf  
`params`: [下のエンコードパラメータ参照](#エンコードパラメータ)

### 録画済みのストリーミング再生
`String getNonEncRecordedMovie(String programId)`

URLを返却  
`programId`: 番組ID

### 録画済みのストリーミング再生（エンコード有り）
`String getEncRecordedMovie(String programId, String type, String[] params)`

URLを返却  
`programId`: 番組ID  
`type`: m2ts, f4v, flv, webm, asf  
`params`: [下のエンコードパラメータ参照](#エンコードパラメータ)

### ルールの取得
`Rule[] getRules()`

### エンコードパラメータ
null値の場合はURLに含めません  
値がない場合は必ずnull値を設定してください

配列 | 説明 | 選択, 例
--- | ---- | ---
\[0\] | コンテナフォーマット | mpegts, flv, asf, webm
\[1\] | 動画コーデック | copy, libvpx, flv, libx264, wmv2
\[2\] | 音声コーデック | copy, libvorbis, libfdk_aac, wmav2
\[3\] | 動画ビットレート
\[4\] | 音声ビットレート
\[5\] | 映像サイズ | 例:1280x720
\[6\] | 映像フレームレート | 例:24


# PUT
### 予約の追加
`ChinachuResponse putReserve(String programId)`

`programId`: 番組ID

### 自動予約のスキップ
`ChinachuResponse reserveSkip(String programId)`

`programId`: 番組ID

### 自動予約のスキップ解除
`ChinachuResponse reserveUnskip(String programId)`

`programId`: 番組ID

### 録画済みリストのクリーンアップ
`ChinachuResponse recordedCleanUp()`


# DELETE
### 予約の削除
`ChinachuResponse delReserve(String programId)`

`programId`: 番組ID

### ルールの削除
`ChinachuResponse delRule(String ruleNum)`

`ruleNum`: ルールの番号（0開始）

### 録画済みファイルの削除
`ChinachuResponse delRecordedFile(String programId)`

`programId`: 削除する録画済みファイルの番組ID