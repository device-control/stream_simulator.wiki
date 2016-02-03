本yamlは、scenarioで利用するメッセージフォーマットを記述する。  
contents に指定可能な内容は下表の通りである。

|No|contents||内容|
|:---:|:---|:---|:---|
|1|name | |メッセージエンティティ名称を記述する|
|2|description| |メッセージエンティティに対する説明文を記述する|
|3|using_format| |使用するメッセージフォーマットを記述する<br>（message_formatのcontents.nameを指定）|
|4|values| |各メンバに対する値を設定する。<br>繰り返し指定可能|

values の記述方法は、[[共通メンバに値代入]]を参照すること。

message_entity yamlのサンプルは以下の通り

```yml
# coding: utf-8
content-type: message_entity
content-version: 0.1
contents:
  name: "ＡＢＣcommandメッセージ"
  description: "ＡＢＣコマンドメッセージ"
  using_format: Command
  values:
    command: 0x0001
    param.arg1: 1
    param.arg2: 2

```
