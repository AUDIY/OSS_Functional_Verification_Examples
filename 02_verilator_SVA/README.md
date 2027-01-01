# VerilatorによるSVA検証

## 概要

`exfsm_sva.v` の状態機械を `exfsm_sva_tb.sv` でシミュレーションし、開始信号と出力パルスのタイミングなどをSystemVerilog Assertionsで確認します。

## 前提

- Windowsから実行する場合はWSLを利用できること
- WSL内でVerilatorとGTKWaveが使えること
- `exfsm_sva.bat` をWindowsのコマンドプロンプトから実行すること

## 実行

このディレクトリに移動して実行します。

```bat
exfsm_sva.bat
```

バッチは `-DSVA=1` を付けてビルドし、SVAを有効にしたシミュレーションを実行します。`--no-stop-fail` により、アサーション失敗後もシミュレーションを継続します。完了後にGTKWaveで `exfsm_sva.vcd` を開きます。波形を確認したらGTKWaveを閉じます。

## 確認ポイント

- `start`、`a`、`b`、`c` のパルス幅と発生順序
- `state` の遷移
- Verilatorのログに表示されるアサーション失敗

## 出力

実行ファイルやトレースデータは `obj_dir/`、波形ファイルは `exfsm_sva.vcd` に生成されます。アサーションのサポート状況によっては、意図した検査結果にならない可能性があるため、ログと波形の両方を確認してください。
