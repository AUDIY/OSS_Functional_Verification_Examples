# OSS_Functional_Verification_Examples
Examples of [functional verification with Verilator / SymbiYosys / EQY](https://www.docswell.com/s/AUDIY/ZDM8YD-2026-11-21-132718/38).

## 概要
本リポジトリは、[RTLを語る会#19](https://talkrtl.connpass.com/event/407094/)にて紹介しました「[『経験ゼロ』とは言わない！言わせない！OSS機能検証ツールの紹介](https://www.docswell.com/s/AUDIY/ZDM8YD-2026-11-21-132718/38)」の内容を実際に試すためのサンプルプロジェクト集です。

## 使用するソフトウェア
本サンプルプロジェクトの実行にあたり、以下ソフトウェアをインストールしてください。  
インストール方法については各ソフトウェアの公式ドキュメントに沿ってインストールしてください。
- [Verilator](https://github.com/verilator/verilator)
- [oss-cad-suite](https://github.com/YosysHQ/oss-cad-suite-build)

## サンプルプロジェクト一覧
|ディレクトリ|概要|
|:-|:-|
|[01_verilator_constrained_random](./01_verilator_constrained_random/)|[Verilator](https://www.veripool.org/verilator/)を用いて制約付きランダムを行う例です。|
|[02_verilator_SVA](./02_verilator_SVA/)|[Verilator](https://www.veripool.org/verilator/)を用いてSystemVerilog Assertion (SVA)を行う例です。|
|[03_verilator_functional_coverage](./03_verilator_functional_coverage/)|[Verilator](https://www.veripool.org/verilator/)を用いて機能カバレッジを行う例です。|
|[04_verilator_UVM](./04_verilator_UVM/)|[Verilator](https://www.veripool.org/verilator/)を用いてUniversal Verification Methodology (UVM)を行う例です。|
|[05_sby_formal](./05_sby_formal/)|[sby (SymbiYosys)](https://github.com/YosysHQ/sby)を用いてフォーマルプロパティチェックを行う例です。|
|[06_eqy_equivalence](./06_eqy_equivalence/)|[eqy (Equivalence checking with Yosys)](https://github.com/YosysHQ/eqy)を用いてフォーマル等価性検証を行う例です。|

## License
当リポジトリは[CERN OHL-P v2](https://gitlab.com/ohwr/project/cernohl/-/wikis/uploads/3eff4154d05e7a0459f3ddbf0674cae4/cern_ohl_p_v2.txt)でライセンスしますので、ライセンスの範囲でご自由にご利用ください。
  
Copyright AUDIY 2026 - 2027.

This source describes Open Hardware and is licensed under the CERN-OHL-W v2

You may redistribute and modify this documentation and make products using it under the terms of the CERN-OHL-W v2 (https://cern.ch/cern-ohl). 

This documentation is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-W v2 for applicable conditions.

Source location: https://github.com/AUDIY/FIR_x2

As per CERN-OHL-W v2 section 4.1, should You produce hardware based on these sources, You must maintain the Source Location visible on the external case of the FIR_x2 or other product you make using this documentation.
