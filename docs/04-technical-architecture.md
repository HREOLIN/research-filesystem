# 04. Technical Architecture

更新日期：2026-05-24

## 1. 架构目标

技术架构需要满足以下目标：

- 支持多云资源接入
- 支持持续同步和增量更新
- 支持网络与存储统一建模
- 支持规则分析、成本分析和拓扑展示
- 支持后续扩展到更多云厂商和本地系统

## 2. 高层架构

```mermaid
flowchart LR
    A["Cloud Accounts<br/>AWS / Azure / GCP"] --> B["Collectors"]
    A2["Edge / Enterprise Products<br/>Cloudflare / Meraki / NetApp"] --> B
    B --> C["Normalization Layer"]
    C --> D["Asset Graph Store"]
    C --> E["Time-Series / Snapshot Store"]
    D --> F["Rule Engine"]
    E --> F
    D --> G["Topology Service"]
    E --> H["Cost Analysis Service"]
    F --> I["API Layer"]
    G --> I
    H --> I
    I --> J["Web Console"]
    I --> K["Alerts / Reports / Webhooks"]
```

## 3. 模块拆分

### 3.1 Collectors

职责：

- 对接各云厂商 API
- 拉取资源清单和配置元数据
- 生成统一事件

首期 Collector：

- AWS Collector
- Azure Collector
- GCP Collector

后续扩展：

- Cloudflare Collector
- Meraki Collector
- NetApp Collector

### 3.2 Normalization Layer

职责：

- 把各厂商资源映射为统一领域模型
- 处理字段差异、枚举差异、标签差异
- 建立资源关联关系

示例：

- AWS VPC / Azure VNet / GCP VPC Network 统一映射为 `network.segment.root`
- S3 Bucket / Blob Container / GCS Bucket 统一映射为 `storage.object.container`

### 3.3 Asset Graph Store

职责：

- 保存资源节点和关系边
- 支撑拓扑查询和影响分析

推荐：

- 图数据库，或关系型数据库加关系索引层

核心关系示例：

- `vpc contains subnet`
- `subnet routes_to gateway`
- `load_balancer exposes service`
- `service depends_on bucket`
- `storage replicated_to region`

### 3.4 Snapshot Store

职责：

- 保存资源快照和历史版本
- 用于变更审计、报表、趋势分析

推荐：

- 对象存储保存原始快照
- 关系型数据库保存索引

### 3.5 Rule Engine

职责：

- 运行安全、配置、成本和治理规则

首期规则建议：

- 存储桶公开访问
- 未开启加密
- 未配置生命周期策略
- 长期未访问但仍在热层
- VPC / VNet 缺少标签
- 负载均衡暴露到公网但无 WAF 标识

### 3.6 Cost Analysis Service

职责：

- 基于资源元数据和账单侧信息做估算
- 输出分层建议和成本异常提示

首期不做：

- 复杂财务结算
- 精确替代官方账单

首期重点：

- 做“结构性建议”和“高概率异常发现”

### 3.7 Topology Service

职责：

- 提供关系图查询
- 做资源路径分析
- 输出变更影响范围

## 4. 领域模型建议

### 4.1 统一资源模型

推荐统一字段：

- `resource_id`
- `cloud`
- `account_id`
- `region`
- `resource_type`
- `name`
- `tags`
- `owner`
- `environment`
- `security_state`
- `cost_signals`
- `last_seen_at`

### 4.2 资源分类

网络分类：

- network
- subnet
- gateway
- route
- firewall_rule
- load_balancer
- dns_endpoint

存储分类：

- object_bucket
- object_container
- file_share
- file_system
- block_volume
- snapshot
- replication_policy

## 5. 数据同步策略

建议采用：

- 首次全量同步
- 周期性增量同步
- 关键资源事件触发更新

同步频率建议：

- 基础资源清单：每 15 到 60 分钟
- 高风险资源：每 5 到 15 分钟
- 成本/生命周期分析：每日批处理

## 6. 安全设计

### 6.1 权限原则

- 最小权限接入
- 只读优先
- 凭据分租户隔离

### 6.2 数据安全

- 所有凭据加密存储
- 所有敏感字段审计访问
- 支持私有化或专有部署预案

### 6.3 合规考虑

- 日志可追溯
- 支持数据驻留策略
- 支持租户隔离

## 7. 技术栈建议

### 后端

- `TypeScript` 或 `Go`
- REST API + async job framework
- Postgres
- Redis
- 对象存储用于快照归档

### 前端

- React
- 图谱与拓扑可视化组件

### 分析层

- 规则引擎可先从代码规则开始
- 后续可扩展为 DSL

## 8. MVP 技术取舍

优先做：

- 只读接入
- AWS 先行
- 关键资源类型先覆盖
- 规则引擎先做确定性规则

暂缓做：

- 实时流式全量事件总线
- 自动修复闭环
- 全面账单系统
- 超复杂路径仿真

## 9. 技术风险

- 不同云厂商的资源模型差异会拉高建模复杂度
- 成本建议若没有足够上下文，容易出现误导
- 拓扑可视化如果没有筛选机制，图会快速失控
- 权限接入体验会直接影响 POC 成功率
