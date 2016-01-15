本yamlは、シミュレートするシナリオを記述する。  
contents に指定可能な内容は下表の通りである。

|No|contents||内容|
|:---:|:---|:---|:---|
|1|name | |シミュレートするシナリオの名称を記述する|
|2|description| |シナリオに対する説明文を記述する|
|3|sequence| |シナリオ開始節|
|4| |command|実行するコマンドを記述する<br>・TCP接続 = :OPEN<br>・TCP切断 = :CLOSE<br>・送信 = :SEND<br>・受信 = :RECEIVE|
|5| |arguments|それぞれのコマンドに応じた入力値を記述する|
※sequence には、 command を複数指定可能で、上から順番にStreamSimulatorがコマンドを解釈し実行する

* scenario_data yamlのサンプルは以下の通り

    ```yml
    # coding: utf-8
    content-type: scenario_data
    content-version: 0.1
    contents:
      name: "XXX機器シミュレートシナリオ"
      description: "XXX機器をシミュレートするためのシナリオ"
      sequence:
        # 接続
        - command: :OPEN
          arguments:
        # 送信
        - command: :SEND
          arguments:
            message_data: "03.10.01_CommandData01"
        # 受信
        - command: :RECEIVE
          arguments:
            expected_data: "03.10.01_CommandData01"
            # expected_format: "03.10.01_Response"
            timeout: 5 # 秒
        # 切断
        - command: :CLOSE
          arguments:
    ```

以下に、各 command の内容を示す。

## :OPEN
:OPEN コマンドは、TCP/UDP 接続情報をもとにTCP/UDP接続を開始する。  
arguments はない。

## :CLOSE
:CLOSE コマンドは、開始したTCP/UDP接続を切断する。  
arguments はない。

## :SEND
:SEND コマンドは、指定したメッセージを送信する。
arguments に指定可能な内容は以下の通り。

|No|arguments|内容|
|:---:|:---|:---|
|1|message_entity|送信するメッセージを記述する。<br>（具体的には message_entityのcontents.name を記述する）|

## :RECEIVE
:RECEIVEコマンドは、指定したメッセージが受信されることを期待している。ここで期待値と違うメッセージを受信した場合、本シーケンス処理を中止し、StreamSimulatorは終了する。
arguments に指定可能な内容は以下の通り。

|No|arguments|内容|
|:---:|:---|:---|
|1|expected_entity|受信するメッセージエンティティを記述する。この場合、受信したメッセージがフォーマットとエンティティが一致しない場合、StreamSimulatorは終了する。<br>（具体的には message_entityのcontents.name を記述する）|
|2|expected_format|受信するメッセージフォーマットを記述する。この場合、受信したメッセージと指定したフォーマットが一致しない場合だけ、StreamSimulatorは終了する。<br>（具体的には message_formatのcontents.name を記述する）|
|3|timeout|受信タイムアウト値（秒）を記述する。指定した時間ないに期待したメッセージが受信されない場合、StreamSimulatorは終了する。<br>※指定がない場合は、無限待ち状態となる




