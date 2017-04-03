本yamlは、シナリオから呼び出されるシーケンス（動作コマンド）を記述する。  
contents に指定可能な内容は下表の通りである。

|No|contents||内容|
|:---:|:---|:---|:---|
|1|name | |シミュレートするシナリオの名称を記述する|
|2|description| |シナリオに対する説明文を記述する|
|3|commands| |シナリオ開始節|
|4| |name|実行するコマンドを記述する<br>・TCP接続 = :OPEN<br>・TCP切断 = :CLOSE<br>・送信 = :SEND<br>・受信 = :RECEIVE<br>・処理待ち = :WAIT<br>・変数設定 = :SET_VARIABLE<br>・オートパイロット開始 = :AUTOPILOT_START<br>・オートパイロット終了 = :AUTOPILOT_END|
|5| |arguments|それぞれのコマンドに応じた入力値を記述する|

※commands には、 command を複数指定可能で、上から順番にStreamSimulatorがコマンドを解釈し実行する

sequence yamlのサンプルは以下の通り

```yml
# coding: utf-8
content-type: sequence
content-version: 0.1
contents:
  name: XXX_Sequence_000
  description: "XXX機器をシミュレートするためのシーケンス_000"
  commands:
    # 接続
    - name: :OPEN
      arguments:

    # 送信
    - name: :SEND
      arguments:
        message_entity: "03.10.01_CommandData01"
        override_values:
          - name: member1_int8
            value: 0x01

    # 受信
    - name: :RECEIVE
      arguments:
        expected_entity: "03.10.01_CommandData01"
        # expected_format: "03.10.01_Response"
        override_values:
          - name: member1_int8
            value: 0x02
        mismatched_action: :NEXT_COMMAND
        timeout: 5 # 秒

    # 待ち
    - name: :WAIT
      arguments:
        time: 10 # 10秒待ち
    - name: :WAIT
      arguments:
        time: :WAIT_FOR_EVER # 無限待ち

    # 変数設定
    - name: :SET_VARIABLE
      arguments:
        exec: ":COUNTER = 5" # :COUNTER変数に5を代入
    - name: :SET_VARIABLE
      arguments:
        exec:
          - ":COUNTER2 = 0" # :COUNTER2変数にゼロを代入
          - ":COUNTER2 = :COUNTER + 5" # :COUNTER2 = :COUNTER + 5 を実行する

    # 切断
    - name: :CLOSE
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

|No|arguments||内容|
|:---:|:---|:---|:---|
|1|message_entity||送信するメッセージを記述する。<br>（具体的には message_entityのcontents.name を記述する）|
|2|override_values||送信するメッセージでオーバーライドしたい項目と値を記述する。<br>yaml配列要素で記述する|
|3||name|オーバーライドする項目名を記述する。<br>（具体的には message_entity の values に設定するメンバ名を記述する）|
|4||value|オーバーライドする値を記述する。|

## :RECEIVE
:RECEIVEコマンドは、指定したメッセージが受信されることを期待している。ここで期待値と違うメッセージを受信した場合、mismatched_action で指定した動作を行う。
arguments に指定可能な内容は以下の通り。

|No|arguments||内容|
|:---:|:---|:---|:---|
|1|expected_entity||受信するメッセージエンティティを記述する。この場合、受信したメッセージがフォーマットとエンティティが一致しない場合、StreamSimulatorは終了する。<br>（具体的には message_entityのcontents.name を記述する）|
|2|expected_format||受信するメッセージフォーマットを記述する。この場合、受信したメッセージと指定したフォーマットが一致しない場合だけ、StreamSimulatorは終了する。<br>（具体的には message_formatのcontents.name を記述する）|
|3|override_values||送信するメッセージでオーバーライドしたい項目と値を記述する。<br>yaml配列要素で記述する|
|4||name|オーバーライドする項目名を記述する。<br>（具体的には message_entity の values に設定するメンバ名を記述する）|
|5||value|オーバーライドする値を記述する。|
|6|mismatched_action||期待値と違うメッセージを受信した場合の動作を記述する。<br>・マッチするまで待ち続ける = :CONTINUE （デフォルト）<br>・シナリオ終了 = :END_OF_SCENARIO<br>・次のコマンドへ進む = :NEXT_COMMAND|
|7|timeout||受信タイムアウト値（秒）を記述する。指定した時間ないに期待したメッセージが受信されない場合、StreamSimulatorは終了する。<br>※指定がない場合は、無限待ち状態となる| 

 * 受信したメッセージが何でもいい場合は、expected_entityまたはexpected_formatに ":ANY" を指定することも可能である。 
この場合、受信するであろう「message_format yaml フォーマット」をあらかじめ作成しておく必要がある。

## :WAIT
:WAITコマンドは、指定した時間(秒)、処理を停止する。  
arguments に指定可能な内容は以下の通り。  

|No|arguments|内容|
|:---:|:---|:---|
|1|time|待ち時間(秒)を記述する。無限待ちを実現したい場合は、:WAIT_FOR_EVERを指定することが可能。|

## :SET_VARIABLE
:SET_VARIABLEコマンドは、本ストリームデータ(yaml)上で使用する変数に対する振る舞い（演算）を記述する。変数は全てシンボルで記述する必要があり、本機能を使って初期値を設定しない場合、全てゼロで初期化される。  
arguments に指定可能な内容は以下の通り。

|No|arguments|内容|
|:---:|:---|:---|
|1|exec|変数に対する振る舞いを記述する。また、yaml配列要素として複数の振る舞いを記述することも可能|

## :AUTOPILOT_START
:AUTOPILOT_STARTコマンドは、オートパイロットに記述された内容を開始する。オートパイロットに関しては[[autopilot yaml フォーマット]]を参照すること。  
arguments に指定可能な内容は以下の通り。

|No|arguments|内容|
|:---:|:---|:---|
|1|name|開始するオートパイロットの名前を記述する。<br>（具体的には autopilot のcontents.name を記述する）|

## :AUTOPILOT_END
:AUTOPILOT_ENDコマンドは、:AUTOPILOT_STARTで指定したオートパイロットを終了する。オートパイロットに関しては[[autopilot yaml フォーマット]]を参照すること。  
arguments に指定可能な内容は以下の通り。

|No|arguments|内容|
|:---:|:---|:---|
|1|name|終了するオートパイロットの名前を記述する。<br>（具体的には autopilot のcontents.name を記述する）|