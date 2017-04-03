StreamSimulatorは、シミュレートに必要な情報全てをyamlファイルで表現している。
StreamSimulatorを動作させるのに必要なyamlファイルは大別すると以下の通りとなる。
* シミュレートするTCP/UDP/WebSocket/Serial情報  
  * stream_setting yaml
* シミュレートするシナリオ情報（動きを表現）  
  * scenario yaml
  * sequence yaml
* 送受信するメッセージフォーマット情報  
  * message_struct yaml
  * message_format yaml
* 送受信するメッセージ情報  
  * message_entity yaml
* 自動動作の情報  
  * autopilot yaml フォーマット

![アプリケーション構成](https://raw.github.com/wiki/device-control/stream_simulator/images/05_yamlデータ構造図.png) 

ここでは、Streamsimulator が必要なyamlファイル群のフォーマットのみを説明することとし、yaml フォーマット自体については説明しない。

## 共通フォーマット

StreamSimulator が利用する各yamlファイルのフォーマットは、共通フォーマットとして以下のサンプルのように content-type、content-version、contents に節に分かれている。
```yml
# サンプル
content-type: stream_setting
content-version: 0.1
contents:
  name: xxx
  description: yyy
```

各節の内容は以下の通りとなる。

|No|節|内容|
|:---:|:---|:---|
|1|content-type|stream_setting / scenario / message_struct / message_format / message_entity が指定可能|
|2|content-version|現在未使用。暫定として 0.1 を指定している|
|3|contents|content-type に指定したものにより内容が異なる|

content-type 指定可能な文言の意味は以下の通りとなる。

|No|content-type|内容|
|:---:|:---------------|:--------------- |
|1|stream_setting|シミュレートするTCP情報を記述する|
|2|scenario|シミュレートするシナリオ（動作仕様）を記述する|
|3|sequence|シナリオから呼び出されるシーケンス（動作コマンド）を記述する|
|4|message_struct|メッセージフォーマットで利用する構造体を記述する|
|5|message_format|メッセージのフォーマットを記述する|
|6|message_entity|メッセージフォーマットを利用したメッセージエンティティ（実際に送受信するメッセージ）を記述する|
|7|autopilot|自動動作の内容を記述する|

以下に、content-type 別のフォーマットを説明する

#### [[stream_setting yaml フォーマット]]  
#### [[scenario yaml フォーマット]]  
#### [[sequence yaml フォーマット]]  
#### [[message_struct yaml フォーマット]]  
#### [[message_format yaml フォーマット]]  
#### [[message_entity yaml フォーマット]]  
#### [[autopilot yaml フォーマット]]  