StreamSimulatorは、シミュレートに必要な情報を全てをyamlファイルで表現している。
StreamSimulatorを動作させるのに必要なyamlファイルは大別すると
* シミュレートするTCP情報
* シミュレートするシナリオ情報（動きを表現）
* 送受信するメッセージフォーマット情報
* 送受信するメッセージ情報

が必要となる。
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
|1|content-type|stream_setting / scenario_data / message_struct / message_format / message_entity が指定可能|
|2|content-version|現在未使用。暫定として 0.1 を指定している|
|3|contents|content-type に指定したものにより内容が異なる|

content-type 指定可能な文言の意味は以下の通りとなる。

|No|content-type|内容|
|:---:|:---------------|:--------------- |
|1|stream_setting|シミュレートするTCP情報を記述する|
|2|scenario_data|シミュレートするシナリオを記述する|
|3|message_struct|メッセージフォーマットで利用する構造体を記述する|
|4|message_format|メッセージのフォーマットを記述する|
|5|message_entity|メッセージフォーマットを利用したメッセージエンティティ（実際に送受信するメッセージ）を記述する|

以下に、content-type 別のフォーマットを説明する

## stream_setting

本yamlは、シミュレートするTCP情報を記述する。
contents に指定可能な内容は下表の通りである。

|No|contents||内容|
|:---:|:---|:---|:---|
|1|name | |シミュレートするTCPの名称を記述する|
|2|description| |説明文を記述する|
|3|parameters| |TCP情報記述開始節|
|4| |type|TCPサーバまたはクライアントを指定する<br>・TCPサーバ = :TCP_SERVER<br>・TCPクライアント = :TCP_CLIENT |
|5| |name|typeに応じた名称を記述する |
|6| |ip|使用するＩＰアドレスを指定する |
|7| |port|使用するポート番号を使用する |


以下にサンプルyamlを示す
```yml
content-type: stream_setting
content-version: 0.1

contents:
  name: "XXX装置TCPサーバ"
  description: "XXX装置のTCP送受信をシミュレートする"
  parameters:
    type: :TCP_SERVER
    name: "TCPサーバ"
    ip: "127.0.0.1"
    port: 7080
```



## scenario_data


本yamlは、シミュレートするシナリオを記述する
contents に指定可能な内容は下表の通りである。

|No|contents||内容|
|:---:|:---|:---|:---|
|1|name | |シミュレートするTCPの名称を記述する|
|2|description| |説明文を記述する|
|3|parameters| |TCP情報記述開始節|
|4| |type|TCPサーバまたはクライアントを指定する<br>・TCPサーバ = :TCP_SERVER<br>・TCPクライアント = :TCP_CLIENT |
|5| |name|typeに応じた名称を記述する |
|6| |ip|使用するＩＰアドレスを指定する |
|7| |port|使用するポート番号を使用する |


以下にサンプルyamlを示す
```yml
# coding: utf-8
content-type: scenario_data
content-version: 0.1

contents:
  name: "V780エミュレートシナリオ"
  description: "V780エミュレートシナリオ"
  sequence:
    # 接続
    - command: open
      arguments:
    # 送信
    - command: send
      arguments:
        message_data: "03.10.01_CommandData01"
    # 受信
    - command: receive
      arguments:
        expected_data: "03.10.01_CommandData01"
        # expected_format: "03.10.01_Response"
        timeout: 5 # 秒
    # 切断
    - command: close
      arguments:
```


## message_struct



## message_format



## message_entity