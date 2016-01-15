本yamlは、scenari, message_entity で利用するメッセージフォーマットを記述する。  
contents に指定可能な内容は下表の通りである。

|No|contents||内容|
|:---:|:---|:---|:---|
|1|name | |メッセージフォーマット名称を記述する|
|2|description| |メッセージフォーマットに対する説明文を記述する|
|3|format| |メッセージフォーマット構造定義開始節<br>以下のメンバ要素を繰り返し指定可能|
|4| |name_jp|メンバ名（日本語）|
|5| |name|メンバ名|
|6| |type|データ型|

各メンバ要素のtypeに指定可能なデータ型は、[[共通メンバ要素]]を参照すること。

message_format yamlのサンプルは以下の通り

```yml
# coding: utf-8
content-type: message_format
content-version: 0.1

contents:
  name: "03.05.01_Command"
  description: "03.05.01 TCP/IP通信条件設定コマンドのフォーマット"
  # フォーマット定義
  format:
    - name_jp: "ヘッダ部"
      name: header
      type: CommandHeaderWithByteCount
```
