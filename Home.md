Welcome to the stream_simulator wiki!

StreamSimulator は下図のようなアプレケーション構成で、それぞれTCP/UDPで接続していることを想定している。  
例えばアプリケーションＡを開発中に、アプレケーションＢからの要求／応答が必要になることがあるが、アプレケーションＢが開発中で提供されない場合や不具合で動作しない場合なで、アプリケーションＡにとっては関係ない問題で開発が滞ることがある。そこで、StreamSimulatorを利用することで、アプリケーションＢの動作を模倣し、アプリケーションＡの開発を容易に進めることが可能となる。

![アプリケーション構成](https://raw.github.com/wiki/device-control/stream_simulator/images/想定アプリケーション配置図.png)

[[StreamSimulator環境構築手順]]

[[StreamSimulatorで使用するyamlフォーマット]]

[[StreamSimulator実行手順]]
