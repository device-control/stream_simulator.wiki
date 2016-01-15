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
