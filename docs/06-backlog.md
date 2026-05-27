# 06. Initial Backlog

更新日期：2026-05-24

这个文件适合直接拆成 GitHub Issues 或 GitHub Project 的初始任务池。

## Epic 1：Cloud Account Onboarding

### Story 1.1

作为用户，我希望接入一个 AWS 账号，以便系统开始发现资源。

验收标准：

- 支持只读权限接入说明
- 可验证接入是否成功
- 失败时给出可读错误提示

### Story 1.2

作为用户，我希望看到接入进度，以便知道系统是否还在同步。

验收标准：

- 显示同步状态
- 显示最近一次同步时间

## Epic 2：Asset Inventory

### Story 2.1

作为平台工程师，我希望看到所有网络资源列表，以便快速盘点环境。

验收标准：

- 可查看 VPC、子网、网关、负载均衡
- 支持按账号、区域、标签筛选

### Story 2.2

作为平台工程师，我希望看到所有存储资源列表，以便排查风险和成本。

验收标准：

- 可查看 Bucket、File Share、Volume
- 支持查看加密、公开访问、生命周期状态

## Epic 3：Topology Visualization

### Story 3.1

作为运维工程师，我希望看到网络拓扑图，以便理解访问路径。

验收标准：

- 支持基础节点和边展示
- 支持点击节点查看详情

### Story 3.2

作为用户，我希望从资源详情页跳转到拓扑视图，以便知道它连接到哪里。

验收标准：

- 详情页提供拓扑入口
- 默认高亮当前资源

## Epic 4：Risk Detection

### Story 4.1

作为安全工程师，我希望识别公网开放的高风险资源，以便优先处置。

验收标准：

- 能识别公网暴露入口
- 支持按严重级别排序

### Story 4.2

作为安全工程师，我希望识别对象存储权限过宽的问题，以便减少数据泄露风险。

验收标准：

- 能识别公共读写或异常访问策略
- 支持查看命中规则原因

### Story 4.3

作为平台工程师，我希望识别未配置生命周期策略的对象存储，以便减少长期成本浪费。

验收标准：

- 能识别未配置生命周期的 Bucket / Container
- 支持导出建议列表

## Epic 5：Cost and Lifecycle Insights

### Story 5.1

作为基础设施负责人，我希望知道哪些存储资源存在明显的分层不合理情况，以便降低账单。

验收标准：

- 输出资源级建议
- 给出建议原因和影响说明

### Story 5.2

作为用户，我希望收到每周成本与风险摘要，以便例行治理。

验收标准：

- 支持邮件或 Web 控制台摘要
- 支持生成固定模板报告

## Epic 6：Audit and Change Tracking

### Story 6.1

作为运维工程师，我希望看到关键资源的最近变更，以便定位故障时间点。

验收标准：

- 展示最近变更记录
- 支持查看前后差异摘要

### Story 6.2

作为负责人，我希望看到高风险变更提醒，以便减少误操作影响。

验收标准：

- 支持高风险规则触发告警
- 支持通知到 webhook

## Epic 7：Platform Foundations

### Story 7.1

作为系统管理员，我希望系统具备租户隔离能力，以便未来服务多个客户。

验收标准：

- 数据按租户隔离
- 权限边界清晰

### Story 7.2

作为开发团队成员，我希望系统具备基础审计日志，以便排查内部问题。

验收标准：

- 记录关键操作日志
- 支持查询最近事件

## 建议的 GitHub Milestones

- Milestone 1：AWS Onboarding + Inventory
- Milestone 2：Risk Engine + Topology
- Milestone 3：Cost Insights + Reporting
- Milestone 4：Azure / GCP Support
