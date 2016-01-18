前提条件：
  * [[StreamSimulator環境構築手順]]に従い、環境を構築してあること
  * [[StreamSimulatorで使用するyamlフォーマット]]に従い、StreamSimulator用データが作成済みであること

StreamSimulator実行するには、実行用rubyスクリプトを作成する必要がある。
実行用rubyスクリプトは、StreamSimulatorとSimulatorDataとを紐づける役割と実行コマンドを定義することが可能である。 
以下に実行用rubyスクリプトの作成方法を示す。

### 実行用rubyスクリプト作成

実行用スクリプトのサンプルは以下の通り。  
また、サンプルスクリプトの(1)～(3)に下記の情報を追記することで実行用スクリプトとなる。

  * (1) … 配置した StreamSimulator の位置（必須）
  * (2) … StreamSimulator データ一式の位置（必須）
  * (3) … 実行したいコマンド（任意）  

```ruby
# 実行サンプルスクリプト(execute.rb)
# coding: utf-8
$LOAD_PATH.unshift(File.expand_path(File.dirname(__FILE__)))

#---------------------------------------------------
# (1) 配置した StreamSimulator 位置を指定
#  本スクリプトの配置位置からの相対パスを指定する必要がある
#  例：require '../../stream_simulator/stream_simulator'
require 'stream_simulator'

#---------------------------------------------------
# (2) StreamSimulator データ一式の位置を指定
#  本スクリプトの配置位置からの相対パスを指定する必要がある
#  例：testdata_path       = 'simulator_data'
simulator_data = 'simulator_data'

Encoding.default_external = 'utf-8'
Encoding.default_internal = 'utf-8'

path = File.expand_path(File.dirname(__FILE__))

# パラメータ設定
$inparam = Hash.new
$inparam[:simulator_data_path] = path+'/' + simulator_data
# シミュレータ生成
$simulator = StreamSimulator.new $inparam

# 既定のコマンド定義
# コマンド：StreamSimulator開始
def start
  $simulator.start
end
#  コマンド：StreamSimulator終了
def stop
  $simulator.stop
end

#---------------------------------------------------
# (3) 使用したいコマンドを追加
#  stream_simulator のメソッド呼び出しを追加することが可能
#  以下サンプルコマンドを追加

# バイナリテキストをバイナリに変換し、メッセージを送信する
def write(message)
  binary_message = message.scan(/.{2}/).collect{|c| c.hex}.pack("C*")
  $simulator.write binary_message
end

# 
def show_message
  $simulator.show_message
end

# 管理しているメッセージフォーマットすべてをバイナリテキストにして表示する
def show_message_format
  $simulator.show_message_format
end

# 本スクリプト実行時に開始コマンドを実行する
start
```

### 実行用rubyスクリプトを実行する

通常のrubyスクリプト同様に実行すだけでよい。  
また、bat ファイルを準備し以下の内容を記述し実行することも可能である。

```Shell
# コマンドプロンプトで以下を実施
> ruby execute.rb
```

実行後、rubyのpry画面が起動するが、特に何もする必要はない。
ただし、「1. 実行用rubyスクリプトを作成する」で「(3) … 実行したいコマンド（任意）」を追加している場合は、この pry 上でコマンドを実行することが可能となる。