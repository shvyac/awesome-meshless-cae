# Awesome Meshless CAE(メッシュレスCAE) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | **日本語**

> **従来のメッシュ生成を必要としない(または大幅に簡略化できる)** CAEツールのキュレーションリストです。粒子法、格子ボルツマン法、MPM、ペリダイナミクス、アイソジオメトリック解析、ボクセル / イマーシブ境界法、AIサロゲートを扱います。

## 目次

- [粒子法(SPH / MPS)](#粒子法sph--mps)
- [格子ボルツマン法(LBM)](#格子ボルツマン法lbm)
- [メッシュフリー固体力学(EFG / ペリダイナミクス / MPM)](#メッシュフリー固体力学efg--ペリダイナミクス--mpm)
- [ボクセル / イマーシブ境界法](#ボクセル--イマーシブ境界法)
- [アイソジオメトリック解析(IGA)](#アイソジオメトリック解析iga)
- [AI / サロゲートモデル](#ai--サロゲートモデル)
- [選び方の目安](#選び方の目安)
- [注意点](#注意点)
- [関連リスト](#関連リスト)
- [コントリビュート](#コントリビュート)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

凡例: 🆓 オープンソース(GitHub / GitLab) · 💼 商用

バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 粒子法(SPH / MPS)

自由表面、飛散、スロッシング、潤滑、大変形に向いています。

- 🆓 [DualSPHysics](https://github.com/DualSPHysics/DualSPHysics) ![](https://shvyac.github.io/b/DualSPHysics/DualSPHysics.svg) - GPU対応のSPHソルバー。
- 🆓 [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) ![](https://shvyac.github.io/b/InteractiveComputerGraphics/SPlisHSPlasH.svg) - SPH流体シミュレーションライブラリ。
- 🆓 [PySPH](https://github.com/pypr/pysph) ![](https://shvyac.github.io/b/pypr/pysph.svg) - SPH用のPythonフレームワーク。
- 🆓 [SPHinXsys](https://github.com/Xiangyu-Hu/SPHinXsys) ![](https://shvyac.github.io/b/Xiangyu-Hu/SPHinXsys.svg) - C++製のマルチフィジックスSPHライブラリ(流体構造連成、固体動力学、SYCLによるGPU対応)。
- 🆓 [TrixiParticles.jl](https://github.com/trixi-framework/TrixiParticles.jl) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/trixi-framework/TrixiParticles.jl.svg) - Julia製の粒子法(SPH)マルチフィジックスシミュレーションフレームワーク。
- 🆓 [diffSPH](https://github.com/tum-pbs/diffSPH) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/tum-pbs/diffSPH.svg) - PyTorch製(GPU対応)の微分可能なSPH。随伴最適化や機械学習向け。
- 💼 [Particleworks](https://prometech.co.jp/en/) - MPS法ベースの粒子ソルバー(プロメテック・ソフトウェア)。
- 💼 [Altair nanoFluidX](https://help.altair.com/hwcfdsolvers/nfx/topics/nanofluidx/overview_nanofluidx_r.htm) - パワートレイン / eモーターの潤滑向けGPU SPH(Altair、現在はシーメンス傘下)。
- 💼 [LS-DYNA (SPH)](https://www.ansys.com/products/structures/ansys-ls-dyna) - 流体構造連成や高速衝突向けのSPH。

## 格子ボルツマン法(LBM)

複雑形状の外部空力・空力音響に向いており、前処理が速いのが特長です。

- 🆓 [Palabos](https://gitlab.com/unigespc/palabos) - 並列格子ボルツマンソルバー。C++標準並列によるマルチGPU版あり。
- 🆓 [waLBerla](https://www.walberla.net) - 大規模並列LBMフレームワーク。
- 🆓 [OpenLB](https://www.openlb.net) - オープンソースのLBMライブラリ(1.9は2025年12月公開。CUDAとHIP/ROCmによるGPU対応)。
- 🆓 [Sailfish](https://github.com/sailfish-team/sailfish) ![](https://shvyac.github.io/b/sailfish-team/sailfish.svg) - GPU向けLBM(現在は積極的に保守されていません)。
- 🆓 [XLB](https://github.com/Autodesk/XLB) ![](https://shvyac.github.io/b/Autodesk/XLB.svg) - 物理ベースML向けの微分可能な格子ボルツマン法Pythonライブラリ(JAX / NVIDIA Warp)。v0.3でマルチGPU・マルチ解像度に対応(Autodesk)。
- 🆓 [FluidX3D](https://github.com/ProjectPhysX/FluidX3D) ![](https://shvyac.github.io/b/ProjectPhysX/FluidX3D.svg) - OpenCLであらゆるGPU / CPUで動く高速・省メモリなLBM(ソース公開、非商用利用のみ無料)。
- 🆓 [lettuce](https://github.com/lettucecfd/lettuce) ![](https://shvyac.github.io/b/lettucecfd/lettuce.svg) - PyTorchベースの格子ボルツマン法フレームワーク。0.3.0でネイティブCUDAコード生成バックエンドを追加(`pip install lettucecfd`)。
- 💼 [Dassault PowerFLOW](https://www.3ds.com/products/simulia/powerflow) - 自動車の空力・空力音響。
- 💼 [Simcenter XFlow](https://plm.sw.siemens.com/en-US/simcenter/fluids-thermal-simulation/xflow/) - LBMベースのCFD(シーメンス)。

## メッシュフリー固体力学(EFG / ペリダイナミクス / MPM)

破壊・亀裂の進展、土砂・粉体の流れ、極端な大変形に向いています。

- 🆓 [Peridigm](https://github.com/peridigm/peridigm) ![](https://shvyac.github.io/b/peridigm/peridigm.svg) - ペリダイナミクスのコード(Sandia)。
- 🆓 [PeriPy](https://github.com/alan-turing-institute/PeriPy) ![](https://shvyac.github.io/b/alan-turing-institute/PeriPy.svg) - Python製ペリダイナミクス(現在は積極的に保守されていません。最終コミットは2021年)。
- 🆓 [Peridynamics.jl](https://github.com/kaipartmann/Peridynamics.jl) ![](https://shvyac.github.io/b/kaipartmann/Peridynamics.jl.svg) - 破壊解析向けの並列(マルチスレッド / MPI)ペリダイナミクスJuliaパッケージ。
- 🆓 [PeriLab.jl](https://github.com/PeriHub/PeriLab.jl) ![](https://shvyac.github.io/b/PeriHub/PeriLab.jl.svg) - Julia製ペリダイナミクスシミュレーションフレームワーク(破壊、HPC。積層造形モジュールはライセンス制)。
- 🆓 [CabanaPD](https://github.com/ORNL/CabanaPD) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/ORNL/CabanaPD.svg) - Cabana / Kokkos ベースの、HPC・GPU向け性能可搬なペリダイナミクス(およびDEM)コード(ORNL)。
- 🆓 [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) ![](https://shvyac.github.io/b/yuanming-hu/taichi_mpm.svg) - Taichi上の高性能MPM。
- 🆓 [Taichi](https://github.com/taichi-dev/taichi) ![](https://shvyac.github.io/b/taichi-dev/taichi.svg) - 多くのMPM / 粒子コードが使う並列プログラミング言語。
- 🆓 [CB-Geo MPM](https://github.com/cb-geo/mpm) ![](https://shvyac.github.io/b/cb-geo/mpm.svg) - 地盤工学向けの高性能な並列MPM(C++)。
- 🆓 [MPM3D-F90](https://github.com/xzhang66/MPM3D-F90) ![](https://shvyac.github.io/b/xzhang66/MPM3D-F90.svg) - 3次元物質点法(MPM)のオープンソースFortranコード。
- 🆓 [Matter](https://github.com/larsblatny/matter) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/larsblatny/matter.svg) - 弾粘塑性レオロジーを備えた、粒状体向けのC++製物質点法(MPM)ソルバー。
- 🆓 [GeoTaichi](https://github.com/Yihao-Shi/GeoTaichi) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Yihao-Shi/GeoTaichi.svg) - Taichiベースの地盤・地球物理向けGPUシミュレータ(MPM、DEM、IGA、FEM連成)。
- 🆓 [MPM-Geomechanics](https://github.com/fabricix/MPM-Geomechanics) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/fabricix/MPM-Geomechanics.svg) - 土や岩盤の大変形向けオープンソースMPMシミュレータ(斜面安定、地すべり、尾鉱ダム)。
- 🆓 [Anura3D](https://www.anura3d.com) - 地盤工学向けMPM(オープンソース版: [GitHub](https://github.com/Anura3D/Anura3D_OpenSource) ![](https://shvyac.github.io/b/Anura3D/Anura3D_OpenSource.svg))。
- 💼 [LS-DYNA (EFG)](https://www.ansys.com/products/structures/ansys-ls-dyna) - 大変形固体向けのElement-Free Galerkin法。

## ボクセル / イマーシブ境界法

CADから直接、設計初期の素早い評価を行う用途に向いています。

- 💼 [Altair Inspire](https://altair.com/inspire) - CAD形状から始めるシミュレーション駆動設計(Altair、現在はシーメンス傘下)。
- 💼 [Ansys Discovery](https://www.ansys.com/products/3d-design/ansys-discovery) - 対話的なモデリングとリアルタイムシミュレーション。

## アイソジオメトリック解析(IGA)

CADのNURBS形状をそのまま使い、メッシュ化による幾何近似を排除します。

- 🆓 [igakit](https://github.com/dalcinl/igakit) ![](https://shvyac.github.io/b/dalcinl/igakit.svg) - IGA用のPythonツールキット。
- 🆓 [GeoPDEs](https://github.com/rafavzqz/geopdes) ![](https://shvyac.github.io/b/rafavzqz/geopdes.svg) - Octave / MATLAB用のIGAパッケージ。
- 🆓 [G+Smo](https://github.com/gismo/gismo) ![](https://shvyac.github.io/b/gismo/gismo.svg) - C++製のIGAライブラリ。
- 💼 [LS-DYNA (IGA)](https://www.ansys.com/products/structures/ansys-ls-dyna) - アイソジオメトリック要素。

## AI / サロゲートモデル

学習後は瞬時に予測できます。教師データは、通常メッシュを使う従来のCAEで作成します。

- 🆓 [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) ![](https://shvyac.github.io/b/NVIDIA/physicsnemo.svg) - 物理ML(機械学習)フレームワーク。
- 🆓 [neuraloperator](https://github.com/neuraloperator/neuraloperator) ![](https://shvyac.github.io/b/neuraloperator/neuraloperator.svg) - Fourier Neural Operator などの実装。
- 🆓 [DeepXDE](https://github.com/lululxvi/deepxde) ![](https://shvyac.github.io/b/lululxvi/deepxde.svg) - 物理情報ニューラルネットワーク(PINN)。
- 💼 [Ansys SimAI](https://www.ansys.com/products/ai/simai) - クラウド型のAIサロゲート(Ansys、現在はSynopsys傘下)。
- 💼 [Altair physicsAI](https://altair.com/physicsai) - HyperWorks内のAIサロゲート(Altair、現在はシーメンス傘下)。
- 💼 [Neural Concept](https://www.neuralconcept.com) - エンジニアリング向けディープラーニングプラットフォーム。

## 選び方の目安

| 用途 | 手法 |
|------|------|
| 大変形、自由表面、飛散 | SPH / MPS |
| 外部空力、空力音響 | LBM |
| 破壊、亀裂の進展 | ペリダイナミクス / EFG |
| 土砂、粉体、極端な大変形 | MPM |
| 設計初期の高速評価 | ボクセル / AIサロゲート |
| 規格対応が必須の構造強度 | 従来のFEM(現状は主流) |

## 注意点

- メッシュレスは前処理が楽ですが、境界条件の扱い、計算コスト(粒子数)、妥当性確認(validation)は課題として残ります。
- OSSの研究用コードの多くは、検証済み・規格対応の妥当性確認が弱く、実務の自動車CAEでは商用ツールが主流です。
- メンテナンスが止まったOSSもあります。採用前に最終コミットを確認してください。
- リンクは変わることがあります。リンク切れを見つけたら、PRでお知らせください。

## 関連リスト

CAE・シミュレーション全般のキュレーションリストです(メッシュレス手法に特化したものは見つかっていません)。

- [qd-cae/awesome-CAE](https://github.com/qd-cae/awesome-CAE) ![](https://shvyac.github.io/b/qd-cae/awesome-CAE.svg) - CAEのフレームワーク・ライブラリ・ソフトウェア全般。
- [kimimgo/awesome-ai-cae](https://github.com/kimimgo/awesome-ai-cae) ![](https://shvyac.github.io/b/kimimgo/awesome-ai-cae.svg) - AI対応のCAEツール(CFD、FEA、SPH、DEM、ニューラルオペレータ、PINN、MCPサーバー)。
- [anlijun/awesome-CAE-software](https://github.com/anlijun/awesome-CAE-software) ![](https://shvyac.github.io/b/anlijun/awesome-CAE-software.svg) - AIを含む、CAEワークフロー全体のソフトウェア。
- [shvyac/awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/shvyac/awesome-cad-cam-cae.svg) - CAD / CAE 関連(同じメンテナー)。
- [tkoyama010/awesome-lattice-boltzmann-method](https://github.com/tkoyama010/awesome-lattice-boltzmann-method) ![](https://shvyac.github.io/b/tkoyama010/awesome-lattice-boltzmann-method.svg) - 格子ボルツマン法のリソース(説明文はまだありません)。
- [tkoyama010/awesome-open-source-cae](https://github.com/tkoyama010/awesome-open-source-cae) ![](https://shvyac.github.io/b/tkoyama010/awesome-open-source-cae.svg) - オープンソースCAE(2023年から更新なし)。

## コントリビュート

PR(Pull Request)を歓迎します。1行1ツールで短い説明を付け、🆓 または 💼 を付けてください。詳細は [CONTRIBUTING.md](CONTRIBUTING.md)(英語)をご覧ください。

## ライセンス

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
