Welcome to the stream_simulator wiki!

StreamSimulator は下図のようなアプレケーション構成で、それぞれTCP/UDP/WebSocket/Serial等で接続していることを想定している。  
![アプリケーション構成](https://raw.github.com/wiki/device-control/stream_simulator/images/想定アプリケーション配置図.png)  
例えば、アプリケーションＡを開発中に、アプレケーションＢからの要求／応答が必要になることがあるが、アプレケーションＢが開発中で提供されない場合や不具合で動作しない場合など、アプリケーションＡにとっては関係ない問題で開発が滞ることがある。そもそも、アプリケーションＡの開発や動作確認を行うために、”アプリケーションＢが必要”となること自体間違っている。  
本課題を解決するには、アプリケーションＡに必要な外部アプリケーションの動作を模倣すれば解決できるが、模倣するのに外部アプリケーションを作成するのと同じだけのコストがかかっては意味がない。  
そこで、StreamSimulatorを利用することで、容易に外部アプリケーションの動作を模倣することができる。
  
以下に環境構築から実行までの手順と外部アプリケーションの振る舞い（動作仕様）の記述方法を示す。


[[StreamSimulator環境構築手順]]

[[StreamSimulatorで使用するyamlフォーマット]]

[[StreamSimulator実行手順]]

[[StreamSimulator実行結果ログ]]

[[StreamSimulatorクラス構成]]
