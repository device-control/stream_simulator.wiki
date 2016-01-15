本yamlは、message_format で利用するデータ構造を記述する。  
contents に指定可能な内容は下表の通りである。

|No|contents||内容|
|:---:|:---|:---|:---|
|1|name | |データ構造名称を記述する|
|2|description| |データ構造に対する説明文を記述する|
|3|struct| |データ構造定義開始節<br>以下のメンバ要素を繰り返し指定可能|
|4| |name_jp|メンバ名（日本語）|
|5| |name|メンバ名|
|6| |type|メンバの型|

* struct yamlのサンプルは以下の通り

    ```yml
    # coding: utf-8
    content-type: struct
    content-version: 0.1
    contents:
      name: "CommonStruct"
      description: "メッセージ送受信用の共通の構造体CommonStruct"
      struct:
        - name_jp: "種別"
          name: kind
          type: :INT8
        - name_jp: "コマンド"
          name: command
          type: :INT16
        - name_jp: "サブコマンド"
          name: command
          type: :INT32
        - name_jp: "名前"
          name: name[128]
          type: :CHAR
    ```

以下に、各メンバ要素のtypeに指定可能なメンバ型は、[[共通メンバ要素]]を参照すること。