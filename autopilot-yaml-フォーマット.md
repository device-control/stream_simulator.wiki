本yamlは、シナリオで指定した動作以外に自動で動作する仕様を記述する。記述できる内容は、大別すると、自動応答と自動送信である。  
contents に指定可能な内容は下表の通りである。

|No|contents||内容|
|:---:|:---|:---|:---|
|1|name | |メッセージエンティティ名称を記述する|
|2|description| |メッセージエンティティに対する説明文を記述する|
|3|parameters| |使用するメッセージフォーマットを記述する<br>（message_formatのcontents.nameを指定）|
|4| |type | 自動応答の場合、:AUTO_RESPONSEを記述、自動送信の場合、:INTERVAL_SEND を記述する|
|5| |arguments|typeに指定した内容より変化する。詳細は事項を参照すること|

autopilot yamlのサンプルは以下の通り

自動応答(AUOT_RESPONSE)のサンプル
```yml
# coding: utf-8
content-type: autopilot
content-version: 0.1
contents:
  name: auto_response
  description: "自動応答"
  parameters:
    type: :AUTO_RESPONSE
    arguments:
      # command00 を受信したら response00 を返す
      - request_format: command00
        response_entity: response00
      # command01 を受信したら response01 を返す
      - request_format: command01
        response_entity: response01
```

自動送信(INTERVAL_SEND)のサンプル
```yml
# coding: utf-8
content-type: autopilot
content-version: 0.1
contents:
  name: interval_send
  description: "自動送信"
  parameters:
    type: :INTERVAL_SEND
    arguments:
      # 1秒間隔でcommand00を送信
      - send_entity: command00
        interval: 1
      # 5秒間隔でcommand01を送信
      - send_entity: command01
        interval: 5
```

以下に、:AUTO_RESPONSEと:INTERVAL_SEND それぞれのtypeについて説明する。  

## :AUTO_RESPONSE
:AUTO_RESPONSE は、受信したメッセージに対応する応答メッセージを記述することで自動応答を表現している。    
arguments に指定可能な内容は以下の通り。  

|No|arguments|内容|
|:---:|:---|:---|
|1|request_format|受信するメッセージフォーマット名を記述する。|
|2|response_entity|受信したメッセージに対する応答メッセージエンティティ名を記述する。|

## :INTERVAL_SEND
:INTERVAL_SEND は、一定間隔でメッセージを送信する内容を記述する。      
arguments に指定可能な内容は以下の通り。  

|No|arguments|内容|
|:---:|:---|:---|
|1|send_entity|送信するメッセージエンティティ名を記述する。|
|2|interval|送信する間隔（秒）を記述する。|