# 02. Competition Matrix

更新日期：2026-05-24

## 1. 网络产品对比

| 产品 | 类别 | 核心能力 | 主要优势 | 主要痛点 | 典型客户 |
| --- | --- | --- | --- | --- | --- |
| AWS VPC | 云基础网络 | 子网、路由、隔离、私网连接 | AWS 生态最成熟，能力完备 | 多账号多地域下复杂度高 | 平台团队、大型云上企业 |
| Azure Virtual Network | 云基础网络 | 虚拟网络、子网、网络策略 | 微软企业生态适配强 | 网络控制面概念较多 | 传统企业、混合云团队 |
| Google Cloud VPC | 云基础网络 | 全局 VPC、子网、私网互联 | 全局网络模型先进 | 与 AWS/Azure 心智差异较大 | 云原生、数据和 AI 团队 |
| AWS CloudFront | CDN / Edge | 静态动态加速、边缘分发 | AWS 原生集成强 | 与非 AWS 架构整合时设计更复杂 | Web、媒体、全球内容分发 |
| Azure Front Door | 全局入口 | CDN、WAF、全局流量调度 | 入口与安全组合完整 | 大型配置管理复杂 | 企业 Web、全球业务系统 |
| Cloudflare CDN | CDN / Edge | 边缘缓存、DDoS 缓解、加速 | 全球覆盖广、上线快 | 深定制架构需额外设计 | 互联网团队、出海业务 |
| Cloudflare One / Magic WAN | SASE / WAN | Zero Trust、站点互联、统一策略 | 连接与安全一体化 | 迁移传统网络思维成本高 | 全球分支、远程办公企业 |
| Cisco Meraki | 云托管企业网络 | 交换、无线、安全、集中管控 | 运维简单、低门槛 | 可定制度不如传统高阶方案 | 门店、分支、教育、零售 |
| Prisma SASE | 企业 SASE | 用户接入、分支接入、策略与安全 | 企业级安全能力成熟 | 实施成本和协同复杂度高 | 高安全行业、大型企业 |
| Zscaler Zero Trust Exchange | Zero Trust | 用户到应用的零信任接入 | 安全与访问模型清晰 | 对组织流程和身份体系要求高 | 跨国企业、合规场景 |

## 2. 存储产品对比

| 产品 | 类别 | 核心能力 | 主要优势 | 主要痛点 | 典型客户 |
| --- | --- | --- | --- | --- | --- |
| AWS S3 | 对象存储 | 海量对象存储、生命周期、归档 | 行业标杆、生态最强 | 计费模型复杂 | 互联网、数据平台、备份归档 |
| AWS EBS | 块存储 | 云盘、快照、性能配置 | 适合数据库和事务系统 | 与计算绑定较深 | EC2、数据库、关键业务 |
| AWS EFS | 文件存储 | 弹性共享文件系统 | 适合容器和共享目录 | 成本需结合吞吐模式精算 | K8s、共享文件场景 |
| Azure Blob Storage | 对象存储 | 分层存储、归档、对象访问 | 企业集成和数据分层友好 | 归档读取前需 rehydrate | 企业备份、日志、静态内容 |
| Azure Managed Disks | 块存储 | 托管云盘 | 和 Azure VM 集成完整 | 性能与成本设计需精细规划 | 传统企业云迁移 |
| Azure Files | 文件存储 | SMB / NFS 共享文件存储 | 适合文件服务器迁移 | 协议与功能有边界 | 文件共享、Lift-and-shift |
| Google Cloud Storage | 对象存储 | 对象存储、分层、数据分析集成 | 与 AI / 分析生态衔接好 | 组织内传统企业认知较弱 | 数据平台、AI 团队 |
| Google Hyperdisk | 块存储 | 高性能可调块存储 | 性能容量解耦更现代 | 仍需平台化治理 | 数据库、性能型业务 |
| Google Filestore | 文件存储 | 托管 NFS 文件服务 | GKE 和共享数据访问自然 | 场景仍偏云原生 | AI / HPC / K8s |
| NetApp ONTAP | 企业统一存储 | 快照、复制、统一数据管理 | 企业级能力深厚 | 学习和许可体系较重 | 混合云、中大型企业 |
| Dell PowerScale | Scale-out NAS | 海量非结构化文件存储 | AI、媒体、归档场景强 | 更偏大型项目 | 科研、媒体、AI |
| Pure FlashArray | 全闪统一存储 | 高性能块/文件/对象 | 简化运维、性能强 | 偏高价值场景 | 数据库、核心业务系统 |

## 3. 哪些产品最值得重点学习

如果你是从职业发展和市场影响力来判断，建议优先级如下：

### 网络

1. AWS VPC
2. Azure Virtual Network
3. Google Cloud VPC
4. Cloudflare One / CDN
5. Cisco Meraki
6. Prisma SASE / Zscaler

### 存储

1. AWS S3
2. Azure Blob Storage / Azure Files
3. Google Cloud Storage
4. NetApp ONTAP
5. Dell PowerScale
6. Pure FlashArray

## 4. 从产品创业角度看，更值得关注的空白

市场上最强的厂商已经把“基础设施本身”做得很成熟，所以新机会通常不在底层资源层，而在控制面和治理层。

更现实的机会包括：

- 多云网络与存储统一可视化
- 成本治理
- 配置与安全风险发现
- 生命周期自动化
- 变更影响分析
- AI 辅助运维与排障

## 5. 结论

如果只选一个最值得长期投入的学习组合：

- 网络：`AWS VPC + Cloudflare One`
- 存储：`AWS S3 + Azure Files + NetApp ONTAP`

理由：

- 这几个产品覆盖云基础设施、企业网络、对象存储、文件存储和企业统一存储几个关键面
- 同时具备市场影响力、岗位需求和产品化参考价值
