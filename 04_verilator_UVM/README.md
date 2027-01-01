# VerilatorによるUVM検証

## 概要

2ポートスイッチのUVMテストベンチをVerilatorでビルド・実行し、波形とカバレッジレポートを確認します。

## 前提

- Windowsから実行する場合はWSLを利用できること
- WSL内でVerilator、GTKWave、`verilator_coverage`、`genhtml` が使えること
- UVM 2020-3.2のソースを `/opt/accellera/1800.2-2020.3.2/src` に配置すること
- `switch.sv` と `switch_tb.sv` がこのディレクトリにあること

## UVMソースの準備

発表資料ではAccellera版ではなく `uvm-verilator` の `uvm-2020-3.2` タグを使用しています。WSL上で次のように配置します。

```sh
wget https://github.com/chipsalliance/uvm-verilator/archive/refs/tags/uvm-2020-3.2.tar.gz
tar -xzf uvm-2020-3.2.tar.gz
sudo mkdir -p /opt/accellera/1800.2-2020.3.2
sudo cp -r uvm-verilator-uvm-2020-3.2/* /opt/accellera/1800.2-2020.3.2/
```

UVMソース一式の取得・配置後、`liblz4-dev` などビルドに必要な依存パッケージもWSLに用意してください。

## 実行

このディレクトリに移動して、Windowsのコマンドプロンプトから実行します。

```bat
verilator_UVM.bat
```

バッチはUVMパッケージを先頭にコンパイルし、トップモジュール `tb` をビルドして実行します。シミュレーション後にGTKWaveで `dump.vcd` を開きます。GTKWaveを閉じるとカバレッジの注釈とHTML出力が続きます。

確認する出力は `obj_dir/coverage.dat`、`coverage/coverage.info`、`coverage/info/` です。

## サンプルRTL/testbenchの入手先

このリポジトリには、バッチが参照する `switch.sv` と `switch_tb.sv` が含まれていないため、現状のままでは実行できません。発表資料が参照するEDA Playgroundの例から用意してください: [UVM Testbench for 2-port switch](https://www.edaplayground.com/x/5LwP)。資料では、UVMのインクルードディレクトリを先に指定し、コンパイル対象の先頭に `uvm_pkg.sv` を置く点が示されています。
