# Network and Storage Research Pack

更新日期：2026-05-24

这个仓库是一套面向 `网络 + 存储` 方向的调研与产品化文档，适合直接同步到 GitHub，作为后续继续迭代的基础资料库。

## 仓库目标

- 帮你快速建立对主流网络与存储产品的市场认知。
- 用软件开发流程的方式，把调研结果沉淀成可执行的产品文档。
- 给出一个合理的产品切入方向，方便后续继续做 PRD、架构设计和 backlog 拆解。

## 当前假设

为了让文档不是“只有调研、没有落地”，这里默认我们准备探索一个产品方向：

`一个面向云原生与混合云团队的网络与存储治理平台`

核心目标：

- 统一盘点多云网络与存储资源
- 看清配置、性能、成本和风险
- 给出自动化治理建议

如果你后续想改成别的方向，比如：

- 存储 SaaS 平台
- SD-WAN / SASE 产品
- 云存储网关
- 网络与存储可观测平台

可以在这个仓库基础上继续改。

## 文档结构

- [docs/01-market-research.md](docs/01-market-research.md)
  市场全景、赛道划分、主流产品、优势与痛点、切入建议。
- [docs/02-competition-matrix.md](docs/02-competition-matrix.md)
  网络与存储产品对比矩阵，适合做快速横向比较。
- [docs/03-product-requirements.md](docs/03-product-requirements.md)
  按软件开发流程写的 PRD 草案。
- [docs/04-technical-architecture.md](docs/04-technical-architecture.md)
  技术架构、模块设计、数据流、集成策略。
- [docs/05-mvp-roadmap.md](docs/05-mvp-roadmap.md)
  MVP 路线图、阶段目标、团队建议、风险控制。
- [docs/06-backlog.md](docs/06-backlog.md)
  可直接拿去拆 GitHub Issues 的初始需求池。
- [docs/07-top-open-source-cloud-storage-projects.md](docs/07-top-open-source-cloud-storage-projects.md)
  GitHub 高星开源云存储项目清单，适合做技术选型和学习路线参考。

## 建议阅读顺序

1. 先看 [docs/01-market-research.md](docs/01-market-research.md)
2. 再看 [docs/02-competition-matrix.md](docs/02-competition-matrix.md)
3. 确认方向后看 [docs/03-product-requirements.md](docs/03-product-requirements.md)
4. 然后看 [docs/04-technical-architecture.md](docs/04-technical-architecture.md)
5. 最后结合 [docs/05-mvp-roadmap.md](docs/05-mvp-roadmap.md) 和 [docs/06-backlog.md](docs/06-backlog.md) 开始执行

## 后续怎么用

- 如果你想把它做成“调研仓库”，继续补充更多厂商、定价、案例和图表。
- 如果你想把它做成“产品启动仓库”，下一步就可以补：
  - 用户访谈记录
  - 原型图
  - API 设计
  - 数据库设计
  - 测试计划
- 如果你想做成 GitHub 项目管理仓库，可以直接把 backlog 拆成 Issues 和 Milestones。

## 说明

- 文档中的市场信息以官方产品页和官方文档为主要参考。
- 其中“痛点”“机会点”部分包含基于产品能力、架构设计和商业模式的归纳判断。
