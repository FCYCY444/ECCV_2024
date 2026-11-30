# ECCV 2024 参考源码

本仓库整理上传的“冠层图”和“叶面斑块”两份代码清单，保留原项目名称并合并重复仓库。

两份清单共 **131** 条记录（冠层图 56、叶面斑块 75），去重后 **93** 个项目，合并 **38** 个重复项。

## 当前状态（2026-11-30）

已导入 **53** 个实际源码快照；**39** 个项目仅保留来源链接；**1** 个导入失败。

仓库已保存 **19,783** 个上游文件，其中 **14,121** 个代码文件。此前只有来源索引的状态已按下表和导入报告更新。

- [完整导入报告](import-reports/eccv2024-import.md)
- [项目清单与状态 CSV](projects.csv)
- [仅保留来源链接的项目及原因](unverified-sources.md)
- 原始清单：[冠层图](sources/冠层图.md)、[叶面斑块](sources/叶面斑块.md)

## 可直接查看的源码

- [rethinking-fpn/predict_sn2yolo.py](rethinking-fpn/predict_sn2yolo.py)
- [WTConv/erf.py](WTConv/erf.py)
- [models/official/__init__.py](models/official/__init__.py)
- [yolov9/benchmarks.py](yolov9/benchmarks.py)
- [sparserefine/scripts/train.py](sparserefine/scripts/train.py)
- [CGRSeg/setup.py](CGRSeg/setup.py)

## 仍未完成的导入

- `google-research`：Unsafe or unmerged upstream path: 'bigger_better_faster/scores/RR2_BBF+\\gamma=0.99.csv'

## 保存方式

每个已导入项目保存原有代码、README、许可证及相关说明，并记录上游固定提交。所有项目按原仓库名建目录；没有用 Git 子模块或空索引代替已标记成功的源码快照。

每个项目的 `SOURCE.md` 和 `UPSTREAM_COMMIT.txt` 给出来源、范围和提交。若上游已经占用这些名称，会保留上游原文件，并将新增说明写为 `IMPORT_*` 文件；准确路径见逐项目 JSON。

快照不包含 Git 历史、外部下载的模型权重/数据集、Git LFS 对象、子模块内容、超过 20 MiB 的文件及不安全的软链接。未运行任何上游安装、训练或推理程序；成功导入表示源码文件与固定提交相符，不表示已完成运行复现。

为控制大型综合仓库的体积，以下项目使用指定范围：

- `models`：仅 `official`, `orbit`, `tensorflow_models` 子目录及仓库根目录文件。
- `google-research`：仅 `fvlm` 子目录及仓库根目录文件。

各项目仍遵循其原有许可证及第三方例外。非商业、署名或 ShareAlike 等条件保留在对应目录的许可文件和来源说明中；本汇总仓库未统一改变这些许可。

原始上传清单中的“待下载”文字作为历史输入保留，当前状态以本 README、`projects.csv` 和导入报告为准。
