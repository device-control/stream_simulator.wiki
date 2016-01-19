本yamlは、scenari, message_entity で利用するメッセージフォーマットを記述する。  
contents に指定可能な内容は下表の通りである。

|No|contents||内容|
|:---:|:---|:---|:---|
|1|name | |メッセージフォーマット名称を記述する|
|2|description| |メッセージフォーマットに対する説明文を記述する|
|3|members| |メッセージフォーマット構造定義開始節<br>以下のメンバ要素を繰り返し指定可能|
|4| |name_jp|メンバ名（日本語）|
|5| |name|メンバ名|
|6| |type|メンバのデータ型|
|3|primary_keys| |受信したメッセージがどのフォーマットか判断するためのメンバーキーを設定する|
|7|default_values| |members節で指定したメンバのデフォルト値を設定する<br>指定がない場合のメンバ値は全てゼロで初期化される|

* 各メンバ要素のtypeに指定可能なデータ型は、[[共通メンバ要素]]を参照すること。
* primary_keysの記述方法は、[[共通メンバに値代入]]を参照すること。  
受信したメッセージがどのフォーマットかを判断するにはprimary_keysが利用される。このprimary_keysに指定されたメンバ値と同値の場合にフォーマット一致と判断する。  
受信したメッセージがprimary_keysに一致した時点で、メッセージはフォーマットサイズで区切られる。
* default_values の記述方法は、[[共通メンバに値代入]]を参照すること。

message_format yamlのサンプルは以下の通り

```yml
# coding: utf-8
content-type: message_format
content-version: 0.1

contents:
  name: "command_format"
  description: "コマンド送信用フォーマット"
  members:
    - name_jp: "コマンド"
      name: command
      type: :INT32
    - name_jp: "パラメータ1"
      name: parameter1
      type: :INT32
    - name_jp: "パラメータ2"
      name: parameter2
      type: :INT32
  # プライマリキーの項目と値を設定
  primary_keys:
    command: 0x12345678
  default_values:
    command: 0x12345678
    parameter1: 1
    parameter2: 2
```
