本yamlは、シミュレートするシナリオを記述する
contents に指定可能な内容は下表の通りである。

|No|contents||内容|
|:---:|:---|:---|:---|
|1|name | |シミュレートするシナリオの名称を記述する|
|2|description| |シナリオに対する説明文を記述する|
|3|sequence| |シナリオ開始節|
|4| |command|実行するコマンドを記述する<br>・TCP接続 = :OPEN<br>・TCP切断 = :CLOSE<br>・送信 = :SEND<br>・受信 = :RECEIVE|
|5| |arguments|それぞれのコマンドに応じた入力値を記述する|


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
