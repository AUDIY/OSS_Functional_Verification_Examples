# Verilatorによる機能カバレッジ

## 概要

Verilatorで機能カバレッジ付きのシミュレーションを実行し、カバレッジデータ、注釈付きレポート、階層レポート、HTMLレポートを生成します。

## 前提

- Windowsから実行する場合はWSLを利用できること
- WSL内でVerilator、`verilator_coverage`、`genhtml` が使えること
- テストベンチ `ex_func_cov_tb.sv` がこのディレクトリにあること

## 実行

このディレクトリに移動して、Windowsのコマンドプロンプトから実行します。

```bat
ex_func_cov.bat
```

バッチはテストベンチをビルド・実行し、次のファイルを生成します。

- `obj_dir/coverage.dat`: 収集したカバレッジデータ
- `coverage/`: 注釈付きソースと `coverage.info`
- `coverage/coverage_report_summary.txt`: サマリレポート
- `coverage/coverage_report_hier.txt`: 階層別レポート
- `coverage/info/`: HTMLレポート

階層別レポートを確認すると、カバレッジのヒット箇所と未ヒット箇所を追いやすくなります。

## テストベンチの入手先

このリポジトリには `ex_func_cov_tb.sv` が含まれていないため、現状のままではバッチを完走できません。発表資料が参照しているEDA Playgroundのサンプルを確認してください: [機能カバレッジのサンプル](https://www.edaplayground.com/x/vxCF)。資料では一部に未サポートの記述がある可能性も示されています。取得したテストベンチをこのディレクトリに置いてから実行してください。
