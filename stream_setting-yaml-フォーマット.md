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
