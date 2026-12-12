[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextTask

[工作流程与验收检查（英文）](docs/WORKFLOW.md)

> 此公共文档仓库以 Framework 规范为基础。实现、发布和运行就绪情况需要分别审查。Framework 的原始材料和历史记录均予保留。
>
> [原始规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextTask/README.md) · [规划与分析](https://github.com/human-centered-computing/nextroadmap/tree/main/NextTask)

> **本地化标准:** 英文是权威版本、默认语言和回退语言。语言选择器提供八种文档版本。 [HCC 政策](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## 仓库与模块依赖

- **独立产品仓库:** [NextTask](https://github.com/human-centered-computing/nexttask)
- [Framework 仓库目录](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**相关模块与仓库（仅供设计参考，不代表已完成运行时集成）：**

- [NextID](https://github.com/human-centered-computing/nextid) · [Framework 规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [Framework 规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)
- [NextVoice](https://github.com/human-centered-computing/nextvoice) · [Framework 规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextVoice/README.md)
- [NextProject](https://github.com/human-centered-computing/nextproject) · [Framework 规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextProject/README.md)

## 用途

NextLife 中用于任务分派、状态跟踪、截止期限和团队协调的应用工作区。

## 反馈集成和职责划分

每条反馈均评估 **（1）答复**、**（2）运营任务**和 **（3）机构转型项目**。当存在可执行任务时，NextTask **只负责运营任务分支**。任务链接至原始反馈、责任单位、截止期限、更新与完成证据。不需要任务时，在原反馈评估中记录原因，而非创建虚假任务。

反复或结构性问题可能同时需要 NextTask 的即时行动，以及 [NextProject](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextProject/README.md) 的长期项目。NextProject 可在此创建相互关联的实施任务。完成任务不自动关闭原始反馈，也不能证明持久改进。反馈入口及自动集成仍为提案，尚未在此仓库部署。

## 架构

应用专用配置、接口和集成在本模块维护。共享开源 Core 组件应独立管理版本，通过 [中央 Core 目录](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md)引用，而不是复制到本模块。

## 已有工作

NextLife 个人仓库中有 [现有应用工作区 NextTask](https://github.com/muratdelen/NextLife/tree/main/apps/NextTask)，可供后续评估和迁移参考；**其源代码和配置并未复制到本仓库**。迁移前须审查依赖、许可证、隐私与机密信息。

**状态:** 仅有文档框架；本仓库尚不包含迁移后的应用实现。
