本yamlは、シミュレートするシナリオ（動作仕様）を記述する。  
contents に指定可能な内容は下表の通りである。

|No|contents||内容|
|:---:|:---|:---|:---|
|1|name | |シミュレートするシナリオの名称を記述する|
|2|description| |シナリオに対する説明文を記述する|
|3|sequence| |シナリオ開始節|
|4| |name|実行するシーケンス名を記述する|
※sequence には、 name を複数指定可能で、上から順番にStreamSimulatorが解釈し実行する

scenario yamlのサンプルは以下の通り

```yml
# coding: utf-8
content-type: scenario
content-version: 0.1
contents:
  name: "XXX機器シミュレートシナリオ"
  description: "XXX機器をシミュレートするためのシナリオ"
  sequence:
    - name: XXX_Sequence_000
    - name: XXX_Sequence_001
```


