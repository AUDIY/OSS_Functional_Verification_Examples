# SymbiYosysによるフォーマルプロパティ検証

## 概要

`exfsm_formal.v` の状態機械について、SBYで有界モデル検査（BMC）とプロパティ証明（prove）を実行します。タスクとエンジンの設定は `exfsm_formal.sby` に記述されています。

## 前提

- OSS CAD Suiteなどを導入し、WSLまたはLinuxで `sby` が使えること
- `exfsm_formal.sby` と `exfsm_formal.v` が同じディレクトリにあること

## 実行

このディレクトリで実行します。

```sh
sby -f exfsm_formal.sby
```

`all` タスクが選ばれ、BMC（`task_bmc`、`smtbmc` + Z3）とprove（`task_umc`、ABC PDR）の両方が実行されます。個別に実行する場合は次の通りです。

```sh
sby -f exfsm_formal.sby bmccheck
sby -f exfsm_formal.sby umccheck
```

終了後、`exfsm_formal/` 以下のタスク別結果を確認します。ログにPASS/FAILや未完了の状態が出るため、最後まで実行されたかも確認してください。

## GUIで実行する場合

設定ファイルのあるディレクトリで次を実行します。

```sh
sby-gui
```

GUIに設定とタスクが読み込まれます。実行ボタンから検証し、ログや反例波形を開いて確認します。
