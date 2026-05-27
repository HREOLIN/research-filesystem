# 01. Market Research

更新日期：2026-05-24

## 1. 调研目标

本调研希望回答 4 个问题：

1. 网络和存储领域有哪些最有代表性的产品？
2. 它们分别解决什么问题？
3. 这些产品的优势和痛点是什么？
4. 如果后续要做产品，哪些方向更有机会？

## 2. 调研范围

本次聚焦两大板块：

- 网络：云网络、CDN / 全局流量调度、SASE / Zero Trust、云管网络
- 存储：对象存储、块存储、文件存储、企业级统一存储

调研方式：

- 以官方产品页和官方文档为主
- 结合产品架构特征，归纳优势和痛点
- 以“是否值得长期发展”和“是否适合做产品切入”为视角整理

## 3. 市场全景

### 3.1 网络赛道

网络领域已经从传统“设备驱动”逐步变成“软件定义 + 云托管 + 边缘一体化”。

主要分为 4 类：

- 云基础网络：AWS VPC、Azure Virtual Network、Google Cloud VPC
- 流量分发与边缘加速：AWS CloudFront、Azure Front Door、Cloudflare CDN
- SASE / Zero Trust：Cloudflare One、Palo Alto Prisma SASE、Zscaler
- 云托管企业网络：Cisco Meraki

### 3.2 存储赛道

存储领域已经形成比较清晰的层级分工。

主要分为 4 类：

- 对象存储：AWS S3、Azure Blob Storage、Google Cloud Storage
- 块存储：AWS EBS、Azure Managed Disks、Google Hyperdisk
- 文件存储：AWS EFS、Azure Files、Google Filestore
- 企业统一存储：NetApp ONTAP、Dell PowerScale、Pure FlashArray

## 4. 代表产品调研

### 4.1 网络产品

#### AWS VPC

- 定位：AWS 云上逻辑隔离网络
- 优势：
  - 是 AWS 生态的基础能力，和 EC2、RDS、EKS、S3 等服务集成深
  - 网络模型成熟，适合做多层隔离、混合云接入和大型企业治理
  - 周边产品丰富，如 Transit Gateway、PrivateLink、Route 53、CloudFront
- 痛点：
  - 多账号、多地域、多 VPC 场景下复杂度很高
  - 路由、网关、对等连接、私网访问等能力分散在多个服务里
  - 成本和治理边界不直观，初学者上手门槛偏高
- 适合：
  - 云平台团队、SRE、企业云网络架构师

#### Azure Virtual Network + Azure Front Door

- 定位：Azure 云网络基础设施和全局入口层
- 优势：
  - 与微软企业生态集成强，适合 AD、Windows、Office、混合办公场景
  - Azure Front Door 同时覆盖全局加速、WAF、流量分发和安全分析
  - 对企业“总部 + 分支 + SaaS + 数据中心”架构更友好
- 痛点：
  - 网络、DNS、入口、安全策略往往分散在多个控制面
  - 产品组合灵活但概念较多，初期设计容易出现重叠配置
  - 大型企业场景下权限与治理边界仍然复杂
- 适合：
  - 传统企业上云、混合云和微软生态团队

#### Google Cloud VPC + Cloud Load Balancing

- 定位：Google Cloud 的全球化虚拟网络与负载均衡体系
- 优势：
  - GCP VPC 是全局 VPC 模型，跨地域网络设计更自然
  - 负载均衡支持单 Anycast IP、跨地域流量调度和无需 pre-warming
  - 对 K8s、服务网格、数据分析和 AI 工作负载支持顺滑
- 痛点：
  - 与 AWS/Azure 的网络心智差异较大，迁移学习成本存在
  - 企业市场声量略弱于 AWS 和 Azure
  - 复杂组织治理依赖项目、组织、策略体系协同
- 适合：
  - 云原生平台团队、数据与 AI 基础设施团队

#### Cloudflare One / Magic WAN / CDN

- 定位：全球连接云，覆盖 CDN、边缘安全、SASE、WAN
- 优势：
  - 一张全球边缘网络承载安全、加速、接入和站点互联
  - 上线速度快，适合互联网业务、分支互联和远程办公
  - CDN、WAF、Zero Trust、Tunnel、Magic WAN 能形成产品组合拳
- 痛点：
  - 深度落地时需要重构传统 VPN、专线和边界安全思路
  - 策略模型和流量排障方式与传统网络团队习惯不同
  - 对部分深定制企业网络场景，需要额外设计迁移路径
- 适合：
  - 互联网团队、全球业务团队、零信任转型团队

#### Cisco Meraki

- 定位：云托管企业网络平台
- 优势：
  - 以“简单、云管、低门槛”著称，适合门店、分支、园区
  - 统一 Dashboard 降低配置与运维成本
  - 对没有很强网络工程能力的团队非常友好
- 痛点：
  - 灵活性和底层可控性不如传统高阶网络方案
  - 对云控制面和订阅许可依赖较强
  - 大型复杂网络中可能遇到功能边界
- 适合：
  - 连锁门店、教育、零售、分支网络场景

#### Palo Alto Prisma SASE / Zscaler

- 定位：企业级 Zero Trust / SASE 平台
- 优势：
  - 安全能力成熟，适合远程访问、分支接入、SaaS 安全和统一策略控制
  - 符合企业“从 VPN 转向 Zero Trust”的升级趋势
  - 在高合规、高安全要求行业有较强吸引力
- 痛点：
  - 项目实施通常涉及身份、终端、网络、安全多团队协同
  - 策略梳理复杂，上线过程需要较高治理成熟度
  - 企业级定价通常不便宜
- 适合：
  - 金融、制造、跨国企业、政企安全升级项目

### 4.2 存储产品

#### AWS S3 / EBS / EFS

- 定位：AWS 的对象、块、文件存储体系
- 优势：
  - 覆盖面最完整，几乎所有工作负载都有对应产品
  - S3 是事实上的对象存储行业标杆，生态极强
  - EBS/EFS 与 AWS 计算、备份、归档、数据湖协同成熟
- 痛点：
  - 服务丰富也意味着选型复杂
  - 存储单价不一定是主要成本，请求费、检索费、数据传输费很容易被低估
  - 冷归档层有时延和最短保留期要求
- 适合：
  - 多数云上应用、数据平台、备份归档和大规模互联网业务

#### Azure Blob / Managed Disks / Azure Files

- 定位：Azure 的对象、块、文件存储体系
- 优势：
  - 与微软企业环境、Windows、SMB、AD 集成友好
  - Azure Files 适合传统文件共享、Lift-and-shift、混合办公
  - Blob 分层和归档能力适合企业备份与历史数据管理
- 痛点：
  - 文件协议能力和兼容性存在边界
  - 部分功能需要在网络、权限、同步与本地缓存之间做额外设计
  - Archive 场景读写前的 rehydrate 机制会影响流程设计
- 适合：
  - 传统企业 IT、文件共享迁移、微软技术栈团队

#### Google Cloud Storage / Hyperdisk / Filestore

- 定位：GCP 的对象、块、文件存储体系
- 优势：
  - 对数据分析、AI、K8s、云原生应用支撑自然
  - Hyperdisk 在性能和容量分离调优方面更现代
  - Cloud Storage 与 BigQuery、Dataproc、Vertex AI 协同顺手
- 痛点：
  - 在传统企业存储心智上不如 AWS/Azure/NetApp 强
  - 文件存储与传统 NAS 心智之间仍有迁移适配成本
  - 冷数据分层虽然便宜，但仍需严格做成本治理
- 适合：
  - 数据平台、AI 团队、GKE 团队、云原生初创公司

#### NetApp ONTAP

- 定位：企业级统一数据管理与混合云存储平台
- 优势：
  - 在企业存储市场知名度高，数据管理、快照、复制能力成熟
  - 支持本地与云上统一数据管理思路
  - 非常适合高可靠文件与块场景
- 痛点：
  - 产品体系、许可和运维学习曲线较陡
  - 更适合中大型企业，轻量团队不一定需要这么重的体系
  - 对产品化创业团队来说，正面竞争壁垒较高
- 适合：
  - 企业基础设施团队、存储管理员、混合云客户

#### Dell PowerScale

- 定位：面向海量非结构化数据的 Scale-out NAS
- 优势：
  - 在 AI、媒体、归档、海量文件场景有强势定位
  - 适合处理高容量、水平扩展和统一命名空间需求
  - 企业级品牌与销售渠道成熟
- 痛点：
  - 更偏重中大型场景，小团队或纯软件团队切入难度较高
  - 产品价值主要体现在规模化数据和高性能文件访问
  - 不适合做轻量级通用存储平台的参考模板
- 适合：
  - AI 训练、媒体资产、科研、归档中心

#### Pure FlashArray

- 定位：高性能统一全闪存储平台
- 优势：
  - 强调性能、简化运维、统一块/文件/对象能力
  - 品牌形象现代化，用户通常认可其易用性和性能体验
  - 很适合数据库、关键业务和性能敏感工作负载
- 痛点：
  - 更偏高性能和高价值场景，不是低成本通用方案
  - 对价格敏感型客户吸引力有限
  - 冷数据、归档和海量低频存储不是其主战场
- 适合：
  - 核心业务系统、数据库平台、企业级性能场景

## 5. 归纳出来的行业共性

### 5.1 网络方向的共性机会

- 多云和混合云让网络拓扑越来越碎片化
- 流量路径、访问控制、性能瓶颈和成本问题越来越难统一看清
- 企业正在从“设备管理”转向“策略控制 + 云托管 + 零信任”

### 5.2 存储方向的共性机会

- 大部分团队并不缺“存储服务”，真正缺的是治理能力
- 典型问题不在于能不能存，而在于：
  - 怎么分层
  - 怎么控成本
  - 怎么做数据生命周期管理
  - 怎么做权限和合规
- AI 和数据平台让高吞吐文件存储、对象存储和冷热分层再次成为热点

## 6. 明显痛点

跨网络与存储两个领域，市场上最常见的痛点高度一致：

- 控制面太多：网络、存储、安全、成本、监控分散在多个产品
- 复杂度太高：资源一多，团队很难知道“哪里配错了”
- 成本不可见：冷存储、跨区流量、请求费、复制费常被忽视
- 迁移成本高：一旦深度使用厂商能力，很容易产生平台锁定
- 团队协作断层：网络团队、平台团队、存储团队、安全团队常常用不同语言沟通

## 7. 如果要做产品，比较值得的切入方向

### 方向 A：多云网络与存储治理平台

特点：

- 不直接和 AWS / Azure / GCP 的基础设施硬碰硬
- 更像一个统一控制台和治理引擎
- 对中型企业、平台团队和 MSP 有吸引力

机会点：

- 统一资产盘点
- 配置风险识别
- 成本优化建议
- 生命周期与分层建议
- 变更审计与回滚辅助

### 方向 B：存储成本与生命周期管理

特点：

- 切口更窄，更容易做 MVP
- 可先聚焦对象存储和归档存储

机会点：

- 自动识别冷热数据
- 自动推荐分层
- 预估检索成本和提前删除成本
- 发现“高频读取却放在低频层”的错误配置

### 方向 C：云网络可视化与变更影响分析

特点：

- 非常适合平台团队和云运维团队
- 技术壁垒在于拓扑建模、路径分析和策略模拟

机会点：

- VPC / VNet / Firewall / Peering / NAT / Load Balancer 可视化
- 变更前影响预测
- 访问路径排障
- 网络安全策略检查

## 8. 推荐结论

如果你的目标是“在网络和存储领域长期发展”，优先建议这样排序：

1. 先理解云基础设施主流产品：AWS、Azure、GCP
2. 再理解企业控制面产品：Cloudflare、Meraki、Prisma、Zscaler、NetApp
3. 最后找一个创业或产品切入点：治理、可观测、成本优化、自动化运维

如果你的目标是“做一个有可能落地的软件产品”，建议优先从下面这个组合切：

- 网络：多云拓扑与策略治理
- 存储：对象存储生命周期与成本治理

原因很简单：

- 这个方向不需要你自己建设底层网络或底层存储硬件
- 可以直接对接现有大厂产品
- 用户痛点真实而且长期存在
- MVP 可控，工程化路径相对清晰

## 9. 参考来源

### 网络

- AWS VPC: [docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- AWS CloudFront: [aws.amazon.com/documentation-overview/cloudfront](https://aws.amazon.com/documentation-overview/cloudfront/)
- Azure Virtual Network: [learn.microsoft.com/azure/virtual-network/virtual-networks-overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- Azure Front Door: [azure.microsoft.com/products/frontdoor](https://azure.microsoft.com/en-us/products/frontdoor/)
- Google Cloud VPC: [docs.cloud.google.com/vpc/docs/overview](https://docs.cloud.google.com/vpc/docs/overview)
- Google Cloud Load Balancing: [cloud.google.com/load-balancing/docs/load-balancing-overview](https://cloud.google.com/load-balancing/docs/load-balancing-overview)
- Cloudflare One: [cloudflare.com/cloudflare-one](https://www.cloudflare.com/cloudflare-one/)
- Cloudflare WAN: [developers.cloudflare.com/magic-wan](https://developers.cloudflare.com/magic-wan/)
- Cloudflare CDN: [cloudflare.com/products/cdn](https://www.cloudflare.com/products/cdn/)
- Cisco Meraki: [meraki.cisco.com/platform/cloud-managed-network](https://meraki.cisco.com/platform/cloud-managed-network/)
- Cisco Meraki Platform: [meraki.cisco.com/products/platform](https://meraki.cisco.com/products/platform/)
- Palo Alto Prisma SASE: [paloaltonetworks.com/sase](https://www.paloaltonetworks.com/sase/)
- Zscaler Zero Trust Exchange: [zscaler.com/products/zero-trust-exchange](https://www.zscaler.com/products/zero-trust-exchange)

### 存储

- AWS S3: [aws.amazon.com/s3](https://aws.amazon.com/s3/)
- AWS S3 Pricing: [aws.amazon.com/s3/pricing](https://aws.amazon.com/s3/pricing/)
- AWS Glacier retrieval: [docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects-retrieval-options.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects-retrieval-options.html)
- Azure Blob Storage: [learn.microsoft.com/azure/storage/blobs/storage-blobs-overview](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-overview)
- Azure Blob access tiers: [learn.microsoft.com/azure/storage/blobs/access-tiers-overview](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)
- Azure Files: [learn.microsoft.com/azure/storage/files/storage-files-introduction](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction)
- Azure Disk Storage: [learn.microsoft.com/azure/virtual-machines/windows/about-disks-and-vhds](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/about-disks-and-vhds)
- Google Cloud Storage: [cloud.google.com/storage](https://cloud.google.com/storage)
- Google Cloud Storage classes: [cloud.google.com/storage/docs/storage-classes](https://cloud.google.com/storage/docs/storage-classes)
- Google Hyperdisk: [docs.cloud.google.com/compute/docs/disks/hyperdisks](https://docs.cloud.google.com/compute/docs/disks/hyperdisks)
- Google Filestore: [docs.cloud.google.com/filestore/docs/overview](https://docs.cloud.google.com/filestore/docs/overview)
- NetApp ONTAP: [netapp.com/ontap-data-management-software](https://www.netapp.com/ontap-data-management-software)
- Dell PowerScale: [dell.com/en-us/shop/storage-servers-and-networking-for-business/sf/powerscale](https://www.dell.com/en-us/shop/storage-servers-and-networking-for-business/sf/powerscale)
- Pure FlashArray: [purestorage.com/products/block-file-object-storage.html](https://www.purestorage.com/products/block-file-object-storage.html)
