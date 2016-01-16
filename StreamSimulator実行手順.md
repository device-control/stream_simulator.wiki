StreamSimulator実行手順は以下の通り

前提条件：
* [[StreamSimulator環境構築手順]]に従い、環境を構築してあること
* [[StreamSimulatorで使用するyamlフォーマット]]に従い、StreamSimulator用データが作成済みであること

1. 実行用rubyスクリプトを作成する。  
実行用スクリプトのサンプルは以下の通り。
また、サンプルスクリプトに①～③の情報を記述するだけで実行可能なスクリプトとなる。
  * ①配置した StreamSimulator の位置（必須）
  * ②StreamSimulator データ一式の位置（必須）
  * ③実行したいコマンド（任意）  

```ruby
# 実行サンプルスクリプト
# coding: utf-8
$LOAD_PATH.unshift(File.expand_path(File.dirname(__FILE__)))

#---------------------------------------------------
# ①配置した StreamSimulator 位置を指定
#  本スクリプトの配置位置からの相対パスを指定する必要がある
#  例：require '../../stream_simulator/stream_simulator'
require 'stream_simulator'

#---------------------------------------------------
# ②StreamSimulator データ一式の位置を指定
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
# ③使用したいコマンドを追加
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
