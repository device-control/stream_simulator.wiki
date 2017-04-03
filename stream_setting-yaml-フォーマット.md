本yamlは、シミュレートするTCP情報を記述する。  
contents に指定可能な内容は下表の通りである。

|No|contents||内容|
|:---:|:---|:---|:---|
|1|name | |シミュレートするTCP/UDP/WebSocket/Serialの名称を記述する|
|2|description| |説明文を記述する|
|3|parameters| |TCP/UDP/WebSocket/Serial情報記述開始節|
|4| |type|接続方法を指定する<br>・TCPサーバ = :TCP_SERVER<br>・TCPクライアント = :TCP_CLIENT<br>・UDP = :UDP(not support yet)<br>・WebSocketサーバ = :WEB_SOCKET_SERVER<br>・WebSocketクライアント = :WEB_SOCKET_CLIENT<br>・Serial = :SERIAL |
|5| |name|typeに応じた名称を記述する |
|6| |ip|使用するＩＰアドレスを指定する |
|7| |port|使用するポート番号を使用する |


以下にサンプルyamlを示す
```yml
ontent-type: stream_setting
content-version: 0.1
contents:
  name: XXX_TCPServer
  description: "XXX装置のTCP送受信をシミュレートする"
  parameters:
    type: :TCP_SERVER
    name: "TCPサーバ"
    ip: "127.0.0.1"
    port: 7080
```
