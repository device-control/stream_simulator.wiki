前提条件：
  * [[StreamSimulator環境構築手順]]に従い、環境を構築してあること
  * [[StreamSimulatorで使用するyamlフォーマット]]に従い、StreamSimulator用データが作成済みであること

StreamSimulator実行するには、実行用rubyスクリプトを作成する必要がある。
実行用rubyスクリプトは、StreamSimulatorとSimulatorDataとを紐づける役割と実行コマンドを定義することが可能である。 
以下に実行用rubyスクリプトの作成方法を示す。

### 実行用rubyスクリプト作成

実行用スクリプトのサンプルは以下の通り。  
また、サンプルスクリプトの以下の(1)～(3)の情報を追記することで実行用スクリプトとなる。

  * (1) … 配置した StreamSimulator の位置（必須）
  * (2) … StreamSimulator データ一式の位置（必須）
  * (3) … StreamSimulator 使用するStream名（必須）
  * (4) … StreamSimulator ログの出力先（必須）
  * (5) … 起動時に実行するシナリオ名（任意）
  * (6) … 使用したいコマンド（任意）

```ruby
# coding: utf-8
# 実行サンプルスクリプト(execute_stream_simulator.rb)
$LOAD_PATH.unshift(File.expand_path(File.dirname(__FILE__)))

#---------------------------------------------------
# (1) 配置した StreamSimulator ディレクトリ位置を指定
#  本スクリプトの配置位置からの相対パスを指定する必要がある
#  例：stream_simulator_path = '../../stream_simulator/src/stream_simulator'
require '../../../../stream_simulator/src/stream_simulator'


Encoding.default_external = 'utf-8'
Encoding.default_internal = 'utf-8'

#---------------------------------------------------
# (2) StreamSimulator データ一式の位置を指定
#  本スクリプトの配置位置からの相対パスを指定する必要がある
#  例：simulator_data_path = '../stream_data'
simulator_data_path = '../stream_data'


#---------------------------------------------------
# (3) StreamSimulator 使用するStream名を設定
#  StreamSimulator データに含まれているstream名を設定する必要がある
#  例：stream_setting_name = 'stream_setting'
stream_setting_name = 'tcp_server_setting'


#---------------------------------------------------
# (4) StreamSimulator ログの出力先を指定
#  StreamSimulator のログ出力先を指定する必要がある
#  例：stream_log_path = './log'
stream_log_path = './log'


#---------------------------------------------------
# (5) 起動時に実行するシナリオを追加
#  本スクリプト起動時に実行するシナリオを指定する
#  例：scenario_list = [
#        "tcp_server_scenario",
#      ]
scenario_list = [
  "tcp_server_scenario",
]


# パラメータ設定
$inparam = Hash.new
$inparam[:stream_data_path] = File.expand_path(File.dirname(__FILE__))+"/#{simulator_data_path}"
$inparam[:stream_setting_name] = stream_setting_name
# ストリームログ出力PATHを設定
$inparam[:stream_log_path] = File.expand_path(File.dirname(__FILE__))+"/#{stream_log_path}"
# デバッグログ出力先
$inparam[:debug_log_path] = File.expand_path(File.dirname(__FILE__))+"/stream_simulator.log"
# シミュレータ生成
$simulator = StreamSimulator.new $inparam

# 既定のコマンド定義

# シナリオ実行
def run(scenario_list)
  $simulator.run scenario_list
end


#---------------------------------------------------
# (6) 使用したいコマンドを追加
#  stream_simulator のメソッド呼び出しを追加することが可能
#  以下サンプルコマンドを追加

# 開始
def start
  $simulator.start
end

# 停止
def stop
  $simulator.stop
end

# メッセージを送信する
def write(message)
  $simulator.write message
end

# 管理しているメッセージをバイナリテキストにして表示する
def show_message
  $simulator.show_message
end

# 管理しているメッセージフォーマットをバイナリテキストにして表示する
def show_message_format
  $simulator.show_message_format
end

# 管理しているシナリオを表示する
def show_scenario
  $simulator.show_scenario
end

#  本スクリプト実行時にシナリオを実行する
run scenario_list

```

### 実行用rubyスクリプトを実行する

実行用rubyスクリプト execute_stream_simulator.rb を pry で実行する。  
また、bat ファイルを準備し以下の内容を記述し実行することも可能である。

```Shell
# コマンドプロンプトで以下を実施
> pry -r "./execute_stream_simulator.rb"
```

実行後、rubyのpry画面が起動するが、特に何もする必要はない。
ただし、「1. 実行用rubyスクリプトを作成する」で「(6) … 使用したいコマンド（任意）」を追加している場合は、この pry 上でコマンドを実行することが可能となる。