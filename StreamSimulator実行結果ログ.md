StreamSimulatorを実行すると、[[StreamSimulator実行手順]]に記載した「(4) … StreamSimulator ログの出力先（必須）」にシナリオ名＋.logのファイル名で出力される。  
出力内容は想定通りの動作となったことを示す「ＯＫ」、想定通りでない「ERROR」または「WARNING」が出力され、それら結果に加え動作ログ「LOGS」も出力される。  
以下に、それぞれの出力サンプルを示す。

### OK

本ファイルの先頭に[OK]が記述されていれば、全てシナリオに記載した通りの動作となったことを示す。
```text
[OK]
[LOGS]
->scenario[v780uhf_emulator_scenario]
  position: [1] v780uhf_emulator_scenario
->  sequence[01_id_read_sequence]
    position: [2] v780uhf_emulator_scenario.01_id_read_sequence
->    command[SET_VARIABLE]
      position: [3] v780uhf_emulator_scenario.01_id_read_sequence.SET_VARIABLE
        command set variable: exec=":WRITE_ADDRESS = 0x28800000"
        command set variable: exec=":READ_ADDRESS = 0x28A00000"
        command set variable: exec=":RFCOMMANDINFO_SIZE = 594"
<-    command[SET_VARIABLE]
->    command[OPEN]
      position: [4] v780uhf_emulator_scenario.01_id_read_sequence.OPEN
        command open: name="TCPクライアント", ip="192.168.10.200", port="502"
<-    command[OPEN]
->    command[SEND]
      position: [5] v780uhf_emulator_scenario.01_id_read_sequence.SEND
        command send: name="01_01_01_memory_write_command_entity", message="00000000025CFF6EF00128800000025201089800103C0000000000000000000000000..."
        command send: member_list=
          header.transaction_kind: 0x0000
          
          ...
          
<-    command[RECEIVE]
->    command[SET_VARIABLE]
      position: [114] v780uhf_emulator_scenario.03_data_write_sequence.SET_VARIABLE
        command set variable: exec=":READ_ADDRESS += :RFCOMMANDINFO_SIZE"
<-    command[SET_VARIABLE]
->    command[CLOSE]
      position: [115] v780uhf_emulator_scenario.03_data_write_sequence.CLOSE
        command close: name="TCPクライアント", ip="192.168.10.200", port="502"
<-    command[CLOSE]
<-  sequence[03_data_write_sequence]
<-scenario[v780uhf_emulator_scenario]

```

### ERROR

本ファイルの先頭に[ERROR]が記述されていれば、シナリオ通りの動作となっていないことを示す。  
また、ERRORが発生した時点でシナリオは中断される。
```text
[ERROR]
 position: [15] 99_error_scenario.99_error_sequence.RECEIVE
 message: not same as expected message. value is different.
  expected_message entity="99_03_host_response_entity"
  difference_member_list=
    stored_pc: expected=0x0000 <=> actual=0x3000
    epc_code[2]: expected=0x00 <=> actual=0xAD
    epc_code[5]: expected=0x00 <=> actual=0x13
    epc_code[6]: expected=0x00 <=> actual=0x06
    epc_code[7]: expected=0x00 <=> actual=0x24
    epc_code[8]: expected=0x00 <=> actual=0x13
    epc_code[9]: expected=0x00 <=> actual=0x06
    epc_code[10]: expected=0x00 <=> actual=0x46
    epc_code[11]: expected=0x00 <=> actual=0xC5
[LOGS]
->scenario[99_error_scenario]
  position: [1] 99_error_scenario
->  sequence[99_error_sequence]
    position: [2] 99_error_scenario.99_error_sequence
->    command[SET_VARIABLE]
      position: [3] 99_error_scenario.99_error_sequence.SET_VARIABLE
        command set variable: exec=":WRITE_ADDRESS = 0x28800000"
        command set variable: exec=":READ_ADDRESS = 0x28A00000"
        command set variable: exec=":RFCOMMANDINFO_SIZE = 594"
<-    command[SET_VARIABLE]
->    command[OPEN]
      position: [4] 99_error_scenario.99_error_sequence.OPEN
        command open: name="TCPクライアント", ip="192.168.10.200", port="502"
<-    command[OPEN]
->    command[SEND]
      position: [5] 99_error_scenario.99_error_sequence.SEND
        command send: name="01_01_01_memory_write_command_entity", message="00000000025CFF6EF00128800000025201089800103C000000000000000000000000..."
        command send: member_list=
          header.transaction_kind: 0x0000
        
        ...
        
        not same as expected message. value is different.
          expected_message entity="99_03_host_response_entity"
          difference_member_list=
            stored_pc: expected=0x0000 <=> actual=0x3000
            epc_code[2]: expected=0x00 <=> actual=0xAD
            epc_code[5]: expected=0x00 <=> actual=0x13
            epc_code[6]: expected=0x00 <=> actual=0x06
            epc_code[7]: expected=0x00 <=> actual=0x24
            epc_code[8]: expected=0x00 <=> actual=0x13
            epc_code[9]: expected=0x00 <=> actual=0x06
            epc_code[10]: expected=0x00 <=> actual=0x46
            epc_code[11]: expected=0x00 <=> actual=0xC5
```

### WARNING

本ファイルはシナリオ通りの動作となったが、一部例外の動作があったことを示す[WARNING]が[OK]の直下に出力される。  
[WARNING]の右側の数値は、[WARNING]発生件数を示し、それぞれの発生内容がその後に記載される。  
例：:RECEIVEコマンドのオプションmismatched_actionに「:NEXT_COMMAND」を指定して場合、次のコマンドに進んだ条件がワーニングとして出力される。
```text
[OK]
[WARNING] 2
 1:
 position: [15] 98_warning_scenario.98_warning_sequence.RECEIVE
 message: not same as expected message. value is different.
  expected_message entity="98_03_host_response_entity"
  difference_member_list=
    stored_pc: expected=0x0000 <=> actual=0x3000
    epc_code[2]: expected=0x00 <=> actual=0xAD
    epc_code[5]: expected=0x00 <=> actual=0x13
    epc_code[6]: expected=0x00 <=> actual=0x06
    epc_code[7]: expected=0x00 <=> actual=0x24
    epc_code[8]: expected=0x00 <=> actual=0x13
    epc_code[9]: expected=0x00 <=> actual=0x06
    epc_code[10]: expected=0x00 <=> actual=0x46
    epc_code[11]: expected=0x00 <=> actual=0xC5
 2:
 position: [17] 98_warning_scenario.98_warning_sequence.RECEIVE
 message: not same as expected message. format is different.
  expected_message format="03.10.02_Response"
  actual_message   format="03.08.04_Response"
[LOGS]
->scenario[98_warning_scenario]
  position: [1] 98_warning_scenario
->  sequence[98_warning_sequence]
    position: [2] 98_warning_scenario.98_warning_sequence
->    command[SET_VARIABLE]
      position: [3] 98_warning_scenario.98_warning_sequence.SET_VARIABLE
        command set variable: exec=":WRITE_ADDRESS = 0x28800000"
        command set variable: exec=":READ_ADDRESS = 0x28A00000"
        command set variable: exec=":RFCOMMANDINFO_SIZE = 594"
<-    command[SET_VARIABLE]
->    command[OPEN]
      position: [4] 98_warning_scenario.98_warning_sequence.OPEN
        command open: name="TCPクライアント", ip="192.168.10.200", port="502"
<-    command[OPEN]
->    command[SEND]
      position: [5] 98_warning_scenario.98_warning_sequence.SEND
        command send: name="01_01_01_memory_write_command_entity", message="00000000025CFF6EF00128800000025201089800103C00000000000000000000000000..."
        command send: member_list=
          header.transaction_kind: 0x0000
          
          ...
          
<-    command[RECEIVE]
->    command[SET_VARIABLE]
      position: [26] 98_warning_scenario.98_warning_sequence.SET_VARIABLE
        command set variable: exec=":READ_ADDRESS += :RFCOMMANDINFO_SIZE"
<-    command[SET_VARIABLE]
->    command[CLOSE]
      position: [27] 98_warning_scenario.98_warning_sequence.CLOSE
        command close: name="TCPクライアント", ip="192.168.10.200", port="502"
<-    command[CLOSE]
<-  sequence[98_warning_sequence]
<-scenario[98_warning_scenario]
```