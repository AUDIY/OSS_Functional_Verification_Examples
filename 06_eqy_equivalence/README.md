# EQYによる等価性検証

## 概要

EQYで16段シフトレジスタの実装同士を比較します。設定ファイルはRTL対RTL、RTL対合成ネットリスト、合成ネットリスト同士の4通りです。

## 前提

- OSS CAD Suiteなどを導入し、WSLまたはLinuxで `eqy` が使えること
- 設定ファイルが参照するRTLと合成済みネットリストが同じディレクトリにあること

## 実行

このディレクトリで、比較したい設定ファイルを指定して実行します。

```sh
eqy -f shift_register_delay16_RTL_vs_RTL.eqy
eqy -f shift_register_delay16_reg_RTL_vs_synth.eqy
eqy -f shift_register_delay16_mem_RTL_vs_synth.eqy
eqy -f shift_register_delay16_synth_vs_synth.eqy
```

比較対象は次の通りです。

| 設定ファイル | 比較 |
| --- | --- |
| `shift_register_delay16_RTL_vs_RTL.eqy` | レジスタ配列RTL 対 メモリRTL |
| `shift_register_delay16_reg_RTL_vs_synth.eqy` | レジスタ配列RTL 対 レジスタ実装の合成ネットリスト |
| `shift_register_delay16_mem_RTL_vs_synth.eqy` | メモリRTL 対 メモリ実装の合成ネットリスト |
| `shift_register_delay16_synth_vs_synth.eqy` | 2種類の合成ネットリスト同士 |

各設定は `indata` と `outdata` を比較点として結合し、SBYの `smtbmc` と Boolectorを深さ20で使用します。メモリを推論するRTL側には `memory_map` が指定されています。結果ディレクトリのログで等価性判定とタスクの終了状態を確認してください。
