# dsh-superagent-wiki

本仓库用于记录 **Official DeepSeek Harness** 与 **DSH SuperAgent** 的学习与实践,内容以实际动手验证为准。

## 文档导航(Documentation)

文档位于 [docs/](./docs/) 目录,按以下四类组织;各分类的用途与内容范围见分类目录下的 README:

| 分类 | 说明 | 目录 |
| --- | --- | --- |
| 学习过程(Learning Notes) | 概念、架构与工作机制的学习记录 | [docs/learning-notes](./docs/learning-notes/README.md) |
| 原生配置(Native Configuration) | 官方原生配置整理与实际配置记录 | [docs/native-configuration](./docs/native-configuration/README.md) |
| 实际使用经验(Hands-on Experience) | 真实使用中的操作、问题与解决记录 | [docs/hands-on-experience](./docs/hands-on-experience/README.md) |
| 验证结果(Verification Results) | 功能与行为的验证记录及结论 | [docs/verification-results](./docs/verification-results/README.md) |

## 项目简介

本仓库主要记录以下四类内容:

- **学习过程(Learning Notes)**:从接触到深入的理解与记录,梳理概念、架构与工作机制;
- **原生配置(Native Configuration)**:官方原生配置方式的整理与实际配置记录;
- **实际使用经验(Hands-on Experience)**:真实使用中的操作过程、常见问题与解决方式;
- **验证结果(Verification Results)**:对相关功能与行为的实际验证记录及结论。

记录对象为两个相互关联的项目:

| 项目 | 简介 | 上游仓库 |
| --- | --- | --- |
| Official DeepSeek Harness | DeepSeek 官方 Harness,定位为 "Everything is a Plugin" | [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) |
| DSH SuperAgent | 面向更高自治度的 Agent 系统(原型阶段) | [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) |

## 学习原则(Learning Principles)

本仓库的学习与记录遵循以下四项原则:

### 1. Upstream First(上游优先)

以上游官方资料为第一信息来源:官方文档、官方仓库与官方发布说明优先于任何二手总结。遇到不确定的行为,先核对上游,再结合本仓库的验证记录形成结论。

### 2. Native Configuration First(原生配置优先)

优先使用官方原生的配置方式完成设置。原生配置能够满足需求时,不引入额外的自定义层,保证配置与官方行为一致、便于对照排错。

### 3. Native Operation First(原生操作优先)

日常使用与操作优先通过原生入口与原生工具链完成,保持与官方一致的使用方式,降低因自建流程带来的维护成本。

### 4. Customize Only When Necessary(必要时才定制)

仅当原生能力确实无法满足需求时才进行定制。定制必须记录动机、改动范围与验证结果,并在原生能力覆盖该需求后评估是否回归原生方案。

## 内容约定

- 记录以中文为主,保留必要的 English technical terminology;
- 不收录未经验证的产品能力描述;经验与结论应尽可能附带可复现的验证过程;
- 学习笔记、配置记录与验证结果将随学习过程在本仓库逐步补充。

## License

本项目基于 [MIT License](./LICENSE) 发布。
