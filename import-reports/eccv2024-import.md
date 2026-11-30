# ECCV 2024 源码导入报告

核查日期：2026-11-30。

已导入 **53** 个实际源码快照；**39** 个项目仅保留来源链接；**1** 个导入失败。

已复制 **19,783** 个上游文件，其中 **14,121** 个代码文件；省略 **20** 个文件或子模块项。生成的来源说明和提交记录不计入这些数字。

代码文件按源码、脚本和 notebook 扩展名统计；上游文件总数包含原有 README、许可证、配置等。

## 导入范围与排除项

快照不包含 Git 历史、外部下载的模型权重/数据集、Git LFS 对象、子模块内容、超过 20 MiB 的文件及不安全的软链接。未运行任何上游安装、训练或推理程序；成功导入表示源码文件与固定提交相符，不表示已完成运行复现。

- `models`：仅 `official`, `orbit`, `tensorflow_models` 子目录及仓库根目录文件。
- `google-research`：仅 `fvlm` 子目录及仓库根目录文件。

其余成功项目保留整个仓库的已跟踪文件，并应用上述排除规则。

## 项目结果

| 项目 | 状态 | 上游文件 | 代码文件 | 固定提交 / 原因 |
|---|---|---:|---:|---|
| [PDT_CWC_YOLO-DP](eccv2024-results/PDT_CWC_YOLO-DP.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [rethinking-fpn](eccv2024-results/rethinking-fpn.json) | 已导入 | 550 | 188 | `a7c5ba02a54a4b39c620b56f85b4d89233515c37` |
| [WTConv](eccv2024-results/WTConv.json) | 已导入 | 51 | 32 | `4a84da2218924b3973de2235d641f2ecf969c346` |
| [Agent-Attention](eccv2024-results/Agent-Attention.json) | 仅链接 | 0 | 0 | No repository-level license or redistribution permission in README. Apache-2.0 licenses are present only within downstream/detection and downstream/segmentation; these do not establish a license for agent_transformer, agentsd, or all project additions. Keep whole repository link-only pending clarification. |
| [models](eccv2024-results/models.json) | 已导入 | 2474 | 1866 | `8f3b2e48fff92a7fa8d504908b51a6eb51e868a0` |
| [yolov9](eccv2024-results/yolov9.json) | 已导入 | 120 | 85 | `5b1ea9a8b3f0ffe4fe0e203ec6232d788bb3fcff` |
| [sparserefine](eccv2024-results/sparserefine.json) | 已导入 | 73 | 39 | `8bf3f4b8e78a510b65e923d65a26f38b8f5589e1` |
| [CGRSeg](eccv2024-results/CGRSeg.json) | 已导入 | 1275 | 1100 | `0bc4d30556c6e380ba1e7ea8ab692f84d849ac61` |
| [Isomorphic-Pruning](eccv2024-results/Isomorphic-Pruning.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [instance_augmentation](eccv2024-results/instance_augmentation.json) | 已导入 | 71 | 42 | `8f7647688e8ce8d12841bfcb2ce977b4574e807d` |
| [SR-TOD](eccv2024-results/SR-TOD.json) | 已导入 | 3979 | 2976 | `1c4d93b104450055ecbfed178e6ffbbf1aedc9f6` |
| [CrowdSAM](eccv2024-results/CrowdSAM.json) | 已导入 | 56 | 31 | `c23278e7100cb9a7f7b2db8d11411c79dfd94c63` |
| [CoStudent](eccv2024-results/CoStudent.json) | 已导入 | 577 | 485 | `6cc0c6d419f4ebd397043dd8696dbb8007db44ed` |
| [LPLD](eccv2024-results/LPLD.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [DefectDiffu](eccv2024-results/DefectDiffu.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [FSEL](eccv2024-results/FSEL.json) | 已导入 | 38 | 30 | `f3be46404486f70404c79f1c1b93025e77a7233e` |
| [Label_Assisted_Distillation](eccv2024-results/Label_Assisted_Distillation.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [lift](eccv2024-results/lift.json) | 已导入 | 33 | 22 | `fd6d929a7c2108905c89d76ebf80e16f03877139` |
| [SLS](eccv2024-results/SLS.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [BucketedRankingBasedLosses](eccv2024-results/BucketedRankingBasedLosses.json) | 已导入 | 1542 | 1281 | `fc0ff20f02cff9bce7c329e1b019c263af7f714c` |
| [detection_calibration](eccv2024-results/detection_calibration.json) | 已导入 | 27 | 20 | `bf59c92f5416ac4b66a7c2c67b44487777ff2ea4` |
| [UniFS](eccv2024-results/UniFS.json) | 已导入 | 84 | 64 | `bee4f0a86849dbc2b8bf950c43adb0bde99f6606` |
| [ASR](eccv2024-results/ASR.json) | 已导入 | 32 | 11 | `59c07a3c1945a709d7cd5514be25e9d9c79cc097` |
| [bdc](eccv2024-results/bdc.json) | 已导入 | 884 | 627 | `dfd0257bfa248f1e23d027a9e1a229720678e208` |
| [Knowledge-Distillation-via-ND](eccv2024-results/Knowledge-Distillation-via-ND.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [DRU](eccv2024-results/DRU.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [simple-SFOD](eccv2024-results/simple-SFOD.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [Relation-DETR](eccv2024-results/Relation-DETR.json) | 已导入 | 120 | 109 | `b485955c72452788240600da6d0f0b8cc49f33c7` |
| [GroundingDINO](eccv2024-results/GroundingDINO.json) | 已导入 | 67 | 50 | `856dde20aee659246248e20734ef9ba5214f5e44` |
| [MarvelOVD](eccv2024-results/MarvelOVD.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [MutDet](eccv2024-results/MutDet.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [SMILe-FSOD](eccv2024-results/SMILe-FSOD.json) | 已导入 | 211 | 152 | `1e1a5a7c35a1fd9961afb17a3141a22f0526b80d` |
| [T-Rex](eccv2024-results/T-Rex.json) | 已导入 | 34 | 10 | `e5fd60fb94cd4abb29d5ec180a616e2e0fb36c9f` |
| [CastDet](eccv2024-results/CastDet.json) | 已导入 | 629 | 417 | `e0f28f053d6aa8262de6920b85b4b63fae365f67` |
| [AdaLog](eccv2024-results/AdaLog.json) | 已导入 | 24 | 20 | `75a57d2515521bb1711159ea229d1a37665f3fed` |
| [CLAMP-ViT](eccv2024-results/CLAMP-ViT.json) | 已导入 | 46 | 23 | `76dd4561e26eb1e96adfc36f1bfaac1d3bfa7d12` |
| [4Ds](eccv2024-results/4Ds.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [PaPr](eccv2024-results/PaPr.json) | 仅链接 | 0 | 0 | UTRL §3.1(a) explicitly prohibits distributing, sublicensing, or transferring copies or rights, and its preamble requires a separate paid license for distribution. Academic/research use permission alone does not permit mirroring. |
| [SNP](eccv2024-results/SNP.json) | 已导入 | 25 | 11 | `168603352a65064d271d074be6ca63178bf74d7a` |
| [MaskedKD](eccv2024-results/MaskedKD.json) | 仅链接 | 0 | 0 | No license file found in the complete recursive tree, and README contains no applicable redistribution grant. Keep link-only; do not infer permission from public availability. |
| [SyncOOD](eccv2024-results/SyncOOD.json) | 已导入 | 140 | 99 | `7704e5f9163290c4f85e8d0af4d0e37f27ce98f1` |
| [MOD-UV](eccv2024-results/MOD-UV.json) | 已导入 | 36 | 17 | `8c45106e1a12e500e4b12763a8254b50262506bc` |
| [Plain-Det](eccv2024-results/Plain-Det.json) | 已导入 | 1083 | 740 | `ca4bda1e51d99d1ef07230ed1616fd4c377f1a9e` |
| [google-research](eccv2024-results/google-research.json) | 失败 | 0 | 0 | Unsafe or unmerged upstream path: 'bigger_better_faster/scores/RR2_BBF+\\gamma=0.99.csv' |
| [GenVal](eccv2024-results/GenVal.json) | 仅链接 | 0 | 0 | 指定分支根目录及 README 未发现覆盖 GenVal 自有代码的再分发许可。ControlNet、Grounded-Segment-Anything、relis 等子目录带有其各自第三方许可；relis/LICENSE.txt 明确为 Naver Relis 的 CC BY-NC-SA 4.0 及例外，不能扩展为整个 GenVal 仓库的许可。 |
| [AGLU](eccv2024-results/AGLU.json) | 仅链接 | 0 | 0 | 根目录及 README、classification/README.md 均未发现项目级再分发许可。mmdetection_v3.2/LICENSE 为 Copyright 2018–2023 OpenMMLab Apache-2.0，只能确认该组件，不能覆盖 AGLU 自有分类实现。 |
| [rdnet](eccv2024-results/rdnet.json) | 已导入 | 47 | 28 | `6739093bf0af0ec53af163ff15e91d46d66dbe9e` |
| [SN-Netv2](eccv2024-results/SN-Netv2.json) | 已导入 | 1405 | 1182 | `dd17607f350c704023b4969672ec07c28aa1c4e0` |
| [conformal-od](eccv2024-results/conformal-od.json) | 已导入 | 908 | 584 | `26ce702505eaf2c9354a86c068649e20e7db8b38` |
| [DaSC](eccv2024-results/DaSC.json) | 已导入 | 21 | 16 | `1937cede167940b45d4468ebfb7ecc95a33f3843` |
| [SegVG](eccv2024-results/SegVG.json) | 仅链接 | 0 | 0 | 已核对指定分支根目录、完整递归文件树及 README；未发现项目级许可证文件或明确的代码再分发授权，保留原仓库链接。 |
| [AttnZero](eccv2024-results/AttnZero.json) | 已导入 | 630 | 554 | `671d8f8595ff94232730666c749c4715dba97472` |
| [GoodTeachersExplain](eccv2024-results/GoodTeachersExplain.json) | 已导入 | 74 | 71 | `a1b7bb532bff395988e6695d65a49461bfedb099` |
| [ECCV_MSE_Teacher](eccv2024-results/ECCV_MSE_Teacher.json) | 仅链接 | 0 | 0 | 已核对指定分支根目录、完整递归文件树及 README；未发现项目级许可证文件或明确的代码再分发授权，保留原仓库链接。 |
| [UnicomBenchmark](eccv2024-results/UnicomBenchmark.json) | 仅链接 | 0 | 0 | 根目录、README 和目标 CDDMBench/README.md 未发现 CDDMBench 项目级再分发许可。CDDMBench/Qwen-VL/LICENSE 为第三方组件许可；Multimodal-Intelligent-Traffic-Surveillance/LICENSE 属于另一个无关基准目录。 |
| [ADELLO-LTSSL](eccv2024-results/ADELLO-LTSSL.json) | 已导入 | 597 | 176 | `b5f601346ae5b63b2ffd33daf1a3b4e357d56b9e` |
| [SAM-COD](eccv2024-results/SAM-COD.json) | 仅链接 | 0 | 0 | 根目录及 README 未发现 SAM-COD 自有代码的再分发许可。segment-anything-main 和 PySODEvalToolkit 有第三方许可，不能作为 prompt-adapter.py、Filter_and_Matcher.py 等作者代码的授权。 |
| [Defect_Spectrum](eccv2024-results/Defect_Spectrum.json) | 已导入 | 68 | 52 | `1f0803a294629392a6051ed0e1b4fecf1e2ce47c` |
| [PromptNucSeg](eccv2024-results/PromptNucSeg.json) | 仅链接 | 0 | 0 | 已核对指定分支根目录、完整递归文件树及 README；未发现项目级许可证文件或明确的代码再分发授权，保留原仓库链接。 |
| [ScribblePrompt](eccv2024-results/ScribblePrompt.json) | 已导入 | 375 | 56 | `182c44975f77749b559974ce8db558c8bde57788` |
| [Noisy-COD](eccv2024-results/Noisy-COD.json) | 已导入 | 80 | 47 | `c9d1aec7d99f6bccdb8aa0b3af028d2d186905d2` |
| [ProMerge](eccv2024-results/ProMerge.json) | 已导入 | 29 | 7 | `a5246d6bbbea2cb954d1379fac82a2e4a809dc07` |
| [Weighting-Pseudo-Labels](eccv2024-results/Weighting-Pseudo-Labels.json) | 已导入 | 56 | 21 | `b0492232d773aa372e718ddae425d4c86354c0b2` |
| [Beyond-Pixels](eccv2024-results/Beyond-Pixels.json) | 仅链接 | 0 | 0 | 已核对指定分支根目录、完整递归文件树及 README；未发现项目级许可证文件或明确的代码再分发授权，保留原仓库链接。 |
| [EDAFormer](eccv2024-results/EDAFormer.json) | 已导入 | 336 | 206 | `9f98d76866184544e1151ecaf6b312a4d47c31b5` |
| [semivl](eccv2024-results/semivl.json) | 已导入 | 112 | 47 | `13ee65d6f27e197e0b55d987b346fc880fc811ca` |
| [cat-sam](eccv2024-results/cat-sam.json) | 已导入 | 39 | 30 | `47b513bda0f2a97fe406e4035e434ff43b24b096` |
| [IUF](eccv2024-results/IUF.json) | 仅链接 | 0 | 0 | README 的许可证徽章图像指向 Naereen/StrapDown.js 的许可证状态，链接指向本仓库不存在的 master/LICENSE（复核返回 404）。完整 Git 树中没有许可证文件，不能据该徽章认定 IUF 的许可。 |
| [CONDA](eccv2024-results/CONDA.json) | 仅链接 | 0 | 0 | 已核对指定分支根目录、完整递归文件树及 README；未发现项目级许可证文件或明确的代码再分发授权，保留原仓库链接。 |
| [DHR](eccv2024-results/DHR.json) | 仅链接 | 0 | 0 | 已核对指定分支根目录、完整递归文件树及 README；未发现项目级许可证文件或明确的代码再分发授权，保留原仓库链接。 |
| [DiG](eccv2024-results/DiG.json) | 仅链接 | 0 | 0 | 已核对指定分支根目录、完整递归文件树及 README；未发现项目级许可证文件或明确的代码再分发授权，保留原仓库链接。 |
| [FocusDiffuser](eccv2024-results/FocusDiffuser.json) | 已导入 | 130 | 62 | `372a8fc0092597af606f54efc3f7bea0f1f4d579` |
| [KTSE](eccv2024-results/KTSE.json) | 仅链接 | 0 | 0 | 根目录及 README 未发现 KTSE 自有代码的再分发许可。irn/LICENSE 为 Copyright (c) 2019 Jiwoon Ahn 的 MIT 许可，不能覆盖 KTSE 自有实现。 |
| [OVCamo](eccv2024-results/OVCamo.json) | 已导入 | 34 | 29 | `419c16beea40a9cf0458199f1172b8bdd37d505d` |
| [PCSS-WSSS](eccv2024-results/PCSS-WSSS.json) | 仅链接 | 0 | 0 | Original listed repository API returns 404. GitHub repository search finds VILAB-git/PCSS-WSSS, whose readme.md explicitly identifies itself as official ECCV 2024 implementation of the same Phase Concentration and Shortcut Suppression paper by Hoyong Kwon et al. Replacement main recursive tree (52 entries, untruncated) has no license/COPYING/NOTICE file and readme.md has no redistribution grant; keep link-only and retain both original and replacement provenance. |
| [SOS](eccv2024-results/SOS.json) | 已导入 | 16 | 9 | `b0641eeb10269f209b9e709e9e08cf13e7059fe2` |
| [CoSA](eccv2024-results/CoSA.json) | 仅链接 | 0 | 0 | Root and complete recursive tree contain no project-wide license/COPYING/NOTICE file; README has no project-wide redistribution grant. Dependency code does not establish a license for the full project. |
| [WPS-SAM](eccv2024-results/WPS-SAM.json) | 仅链接 | 0 | 0 | Root and complete recursive tree contain no project-wide license/COPYING/NOTICE file; README has no project-wide redistribution grant. Dependency code does not establish a license for the full project. |
| [SFRecSAM](eccv2024-results/SFRecSAM.json) | 仅链接 | 0 | 0 | Root and complete recursive tree contain no project-wide license/COPYING/NOTICE file; README has no project-wide redistribution grant. Dependency code does not establish a license for the full project. README also states only core modules and trainable models were released due to confidentiality agreements. |
| [ADA_superpixel](eccv2024-results/ADA_superpixel.json) | 仅链接 | 0 | 0 | Root and complete recursive tree contain no project-wide license/COPYING/NOTICE file; README has no project-wide redistribution grant. Dependency code does not establish a license for the full project. |
| [AnoGen](eccv2024-results/AnoGen.json) | 仅链接 | 0 | 0 | Root and complete recursive tree contain no project-wide license/COPYING/NOTICE file; README has no project-wide redistribution grant. Dependency code does not establish a license for the full project. |
| [frest](eccv2024-results/frest.json) | 仅链接 | 0 | 0 | Root and complete recursive tree contain no project-wide license/COPYING/NOTICE file; README has no project-wide redistribution grant. Dependency code does not establish a license for the full project. |
| [I-MedSAM](eccv2024-results/I-MedSAM.json) | 仅链接 | 0 | 0 | Root and complete recursive tree contain no project-wide license/COPYING/NOTICE file; README has no project-wide redistribution grant. Dependency code does not establish a license for the full project. |
| [Skeleton-Recall](eccv2024-results/Skeleton-Recall.json) | 已导入 | 18 | 11 | `c7bac3c72ca7bb4f3d891235f051f0c4d07d7229` |
| [TQDM](eccv2024-results/TQDM.json) | 已导入 | 202 | 188 | `75168af4598f6345292add7f43e686b4c223f145` |
| [VCP-CLIP](eccv2024-results/VCP-CLIP.json) | 已导入 | 34 | 19 | `f87a3f6dafe1641fd6b88130393032af3ac0cf65` |
| [GALoss](eccv2024-results/GALoss.json) | 仅链接 | 0 | 0 | Root and complete recursive tree contain no project-wide license/COPYING/NOTICE file; README has no project-wide redistribution grant. Dependency code does not establish a license for the full project. |
| [ACUMEN](eccv2024-results/ACUMEN.json) | 仅链接 | 0 | 0 | Root and complete recursive tree contain no project-wide license/COPYING/NOTICE file; README has no project-wide redistribution grant. Dependency code does not establish a license for the full project. |
| [Token-Adapter](eccv2024-results/Token-Adapter.json) | 已导入 | 5 | 3 | `619045459e67c21c62a304a7e03cbe898269e6a5` |
| [SCoSPARC](eccv2024-results/SCoSPARC.json) | 仅链接 | 0 | 0 | Root and complete recursive tree contain no project-wide license/COPYING/NOTICE file; README has no project-wide redistribution grant. Dependency code does not establish a license for the full project. |
| [ClearCLIP](eccv2024-results/ClearCLIP.json) | 已导入 | 158 | 75 | `ad68a404d55d48d27330b93554eb64a234ff717f` |
| [tokenize-anything](eccv2024-results/tokenize-anything.json) | 已导入 | 58 | 43 | `9cefd56ab79438b8087e79cd1ca54efa0b9c27a8` |
| [AdaCLIP](eccv2024-results/AdaCLIP.json) | 已导入 | 70 | 58 | `b762ac40c3f33c77e7e513e48cb436f059d456da` |

## 逐项省略记录

具体路径、原因及原 blob SHA 见各项目 JSON 记录的 `omitted` 字段；`files` 字段列出实际复制的全部文件和原始 blob SHA。
