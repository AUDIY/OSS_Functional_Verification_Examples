# Verilatorによる制約付きランダム検証

## 概要

`random_example_tb.sv` の `exrandom` クラスで制約付きランダム値を10回生成します。生成値は `a`, `x`, `y`, `z` の範囲や相互条件を満たします。

## 前提

- Windowsから実行する場合はWSLを利用できること
- WSL内で `verilator` とC++ビルド環境が使えること
- `random_example.bat` をWindowsのコマンドプロンプトから実行すること

## 実行

このディレクトリに移動して実行します。

```bat
random_example.bat
```

バッチはWSLでVerilatorを起動して `random_example_tb.sv` をビルドし、生成された `obj_dir/Vrandom_example_tb` を実行します。端末にランダム値が10組表示され、最後にシミュレーションが終了します。

## 手動実行

同じディレクトリをWSLから開き、次のコマンドを実行できます。

```sh
verilator --cc --binary --timing --hierarchical --trace-vcd --trace-params \
  --trace-structs --coverage --assert --trace-underscore -j 0 \
  -Wno-IMPLICITSTATIC -Wno-WIDTHTRUNC random_example_tb.sv
./obj_dir/Vrandom_example_tb
```

## 出力

コンパイル生成物は `obj_dir/` に作られます。実行時の値は標準出力で確認します。
