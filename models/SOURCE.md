# models — 来源与导入状态

**当前状态：已导入实际源码快照。**

- 原仓库：https://github.com/tensorflow/models
- 核查日期：2026-11-30
- 论文编号：E24-3405
- 研究方向：冠层图、叶面斑块
- 许可：Apache-2.0

## 许可说明

保留上游许可证、版权及全部第三方声明；本仓库不对各项目统一重新授权。

核查依据：

- https://github.com/tensorflow/models/blob/master/LICENSE

## 实际快照

- 上游分支：`master`
- 固定提交：`8f3b2e48fff92a7fa8d504908b51a6eb51e868a0`
- 导入范围：official, orbit, tensorflow_models。指定子目录时，同时保留根目录文件。
- 已复制上游文件：2474；其中代码文件：1866。
- 上游源码按字节保留；未运行其安装、训练或其他程序。
- 超过 20 MiB 的文件、Git LFS 指针及对象、子模块和指向项目外部的软链接不在本快照内。
- 逐文件 SHA、实际省略项及统计：[`导入记录`](../import-reports/eccv2024-results/models.json)。

## 原始输入清单（存档）

以下文字保留上传清单的原貌，其中“待下载”等历史描述不代表当前状态；以本页顶部及导入记录为准。

### 冠层图

E24-3405

MobileNetV4: Universal Models for the Mobile Ecosystem

- 作者官方组件。使用 Model Garden 的 MobileNetV4 相关实现，重点查 UIB 和纯卷积分支。 [作者仓库](https://github.com/tensorflow/models)
- 待下载。本地代码目录为 `D:\mianyeman\paper\ECCV2024\参考代码\models`。
- 查看入口 [MobileNet 骨干源码](https://github.com/tensorflow/models/blob/master/official/vision/modeling/backbones/mobilenet.py)、[README](https://github.com/tensorflow/models/blob/master/README.md)。[Apache-2.0](https://github.com/tensorflow/models/blob/master/LICENSE)。

### 叶面斑块

E24-3405

MobileNetV4: Universal Models for the Mobile Ecosystem

- 作者官方组件。使用 Model Garden 的 MobileNetV4 相关实现，重点查 UIB 和纯卷积分支。 [作者仓库](https://github.com/tensorflow/models)
- 待下载。本地代码目录为 `D:\mianyeman\paper\ECCV2024\参考代码\models`。
- 查看入口 [MobileNet 骨干源码](https://github.com/tensorflow/models/blob/master/official/vision/modeling/backbones/mobilenet.py)、[README](https://github.com/tensorflow/models/blob/master/README.md)。[Apache-2.0](https://github.com/tensorflow/models/blob/master/LICENSE)。
