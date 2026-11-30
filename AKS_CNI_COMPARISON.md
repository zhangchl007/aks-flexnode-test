# AKS Flex Nodes：Azure CNI 与 no-CNI 对比

资料与实测核对日期：2026-11-30。本文区分 **Microsoft Learn 的说明**、
**公开源码的行为**和**本项目实测**，不把预览结果当作所有区域或版本的保证。

**结论：**已有 Azure CNI 集群不必为了尝试外部主机接入而改 CNI 或重建。
但把 VM 加入 Kubernetes、让工作负载网络可用、创建 ARM FlexNodes pool 并注册
Machine，是三项不同的验收。A/B 验证了历史接入与 GPU 路径；B 的 ARM pool 请求
被服务端拒绝。C 验证了 `networkPlugin=none` + Unbounded-Net 的 CPU 端到端流程。

## 两种集群配置有什么不同

| 维度 | Azure CNI（A/B） | no-CNI / BYO CNI（C） |
| --- | --- | --- |
| ARM 集群属性 | `networkProfile.networkPlugin=azure`；仅凭 `azure` 不能判断是 Overlay、Pod Subnet 或 Node Subnet，也不能判断是否使用 Cilium 数据面。 | `networkProfile.networkPlugin=none`；AKS 不预装 CNI，不代表运行时没有 CNI。 |
| AKS 托管节点 | 保留 AKS 管理的 Azure CNI；Pod IP 取自独立的 Overlay CIDR 或 Azure VNet 子网，取决于配置。 | 客户安装并运维 CNI；由该插件负责 Pod IP 分配和路由。即使是 BYO CNI，也要规划 AKS Pod CIDR、Service CIDR 和 DNS Service IP。 |
| 外部 Flex 节点 | Learn 明确允许接入已有 Azure CNI 或 Azure CNI powered by Cilium 集群，但 AKS 托管插件及其 Pod 网络、网络身份和策略能力不会延伸到 Flex 节点。客户必须提供兼容的 CNI 和连通性。 | C 在托管节点与 Flex 节点两端使用自管 Unbounded-Net，通过两套 Site 的 Pod CIDR 和 SitePeering 建立跨站点网络。 |
| 底层网络与服务 | 必须独立验证外部网络与托管节点之间的可达性。历史 A/B 用双向 VNet peering 和 Flex 专用 kube-proxy；不是所有 Azure CNI 模式的通用配置。 | C 用同一个 VNet 内两个可路由子网作为底层网络，由 Unbounded-Net 提供 Pod 网络和 Flex 侧 kube-proxy。SitePeering 不是 Azure VNet peering。 |
| ARM FlexNodes pool | Learn 的接入说明没有把已有 Azure CNI 限定为 token-only，也没有承诺任意 Azure CNI 配置都能创建 pool。本次 B 在两个预览 API 上均被拒绝。 | Learn 与上游主流程从 `none` 开始，再安装 Unbounded-Net、创建 pool 和接入主机；C 实测 pool 与 Machine 均为 `Succeeded`。 |
| 运维与支持 | AKS 管理托管节点上的 Azure CNI；客户负责 Flex 侧网络和与集群的互通。 | 客户还要管理托管侧的自管 CNI。Learn 将 CNI 相关问题与 AKS 控制平面或文档所述集成的缺陷分开处理；Flex 预览为尽力支持，不用于生产。 |

公网或私网 API 是另一项决策。主机能访问 API HTTPS，不代表两侧 Pod、ClusterIP
和 DNS 互通，也不代表 API Server 能回连 Flex kubelet 执行 `logs`、`exec` 或
`port-forward`。C 实测验证了双向 Pod/Service HTTP、DNS 和 `logs`/`exec`；
未将结果外推到 `port-forward`、GPU 或生产环境。

## 为什么加入 VM 不一定要先创建 pool

- **只验证 Kubernetes 接入：**上游仍提供 bootstrap-token-only 的独立评估路径。
  Token 用于取得 Kubernetes 凭据；没有持久 Azure 身份时，ARM Machine 注册仅为
  best effort，不能持续通过 ARM 协调 Machine 状态。A/B 的历史 GPU 验证走的是此路径。
- **验证完整预览路径：**先创建逻辑 `FlexNodes` pool，再给主机身份授予该 pool
  范围的 **Azure Kubernetes Service Flex Node Agent Role**。主机从 pool 获取
  bootstrap data，agent 注册子资源 Machine。Pool 不会部署 VM，agent 也不会
  替你创建 pool。应分别检查 ARM Machine `Succeeded` 和 Kubernetes Node `Ready`。

### 源码证据：Azure/AKSFlexNode

以下链接固定在 `0573e4324bbf57e3e57dba97c72d2fcb08ce631b`。

| 位置 | 核对结果 |
| --- | --- |
| [Operator guide](https://github.com/Azure/AKSFlexNode/blob/0573e4324bbf57e3e57dba97c72d2fcb08ce631b/docs/usage/getting-started.md) 与 [Joining nodes](https://github.com/Azure/AKSFlexNode/blob/0573e4324bbf57e3e57dba97c72d2fcb08ce631b/docs/usage/joining-nodes.md) | 完整流程明确先创建 pool；区分 Azure 主机身份与短期 Kubernetes bootstrap 凭据。 |
| [`ListBootstrapData` 调用](https://github.com/Azure/AKSFlexNode/blob/0573e4324bbf57e3e57dba97c72d2fcb08ce631b/pkg/bootstrapdata/bootstrap_data.go#L211-L231) | 使用资源组、集群名和目标 pool 名获取 bootstrap data；不是集群级无 pool 调用。 |
| [Machine ARM 客户端](https://github.com/Azure/AKSFlexNode/blob/0573e4324bbf57e3e57dba97c72d2fcb08ce631b/pkg/aksmachine/client_armapi.go#L169) | Machine 资源路径是 `.../agentPools/<pool>/machines/<machine>`。 |
| [配置默认值](https://github.com/Azure/AKSFlexNode/blob/0573e4324bbf57e3e57dba97c72d2fcb08ce631b/pkg/config/config.go#L516-L519) 与 [注册错误处理](https://github.com/Azure/AKSFlexNode/blob/0573e4324bbf57e3e57dba97c72d2fcb08ce631b/pkg/aksmachine/ensure.go#L118-L124) | 未显式指定时，MI、Arc 或 SP 使注册默认为必需；必需时返回错误，否则记录警告后继续。这个默认值按身份决定，不按集群 CNI 决定。见[设计说明](https://github.com/Azure/AKSFlexNode/blob/0573e4324bbf57e3e57dba97c72d2fcb08ce631b/docs/design/agent-and-aks.md#L27)。 |

另外核对了已安装的 `aks-preview` `22.0.0b8`：`agentpool_decorator.py` 的
`_validate_flexnodes_add_options` 和 `_helpers.py` 的 `validate_flexnodes_options`
处理 FlexNodes 参数白名单，并未在这条校验路径中检查集群 CNI。B 的直接 REST
请求绕过 CLI 仍收到同样错误，因此**本次拒绝发生在服务端**；所查公开 agent
源码不能解释 Resource Provider 的内部规则，也不能据此推断其他区域或版本。

## 用实测决定下一步

| 目标 | 已验证结果与建议 |
| --- | --- |
| 保留现有 Azure CNI，验证 GPU 接入 | A/B 的历史流程已验证；A10 的 DRA VectorAdd 通过。保留现有网络，单独复查目标版本、Flex 侧 CNI、GPU 和网络回连。这个结果不等于 ARM 注册成功。 |
| 在 B 验证完整 ARM 管理 | Azure CLI `2.93.0` / `aks-preview` `22.0.0b8`；CLI API `2026-06-02-preview` 和直接 REST `2026-05-02-preview` 均收到 `InvalidParameter: Flex node pools require networkProfile.networkPlugin to be 'none'.` 保留 B 的 Azure CNI；如需继续验证 B，使用[原始请求记录](FLEXNODE_CLUSTER_PORTABILITY.md#2026-11-30-upgraded-cli-and-arm-pool-retest)向 Azure Support 确认。 |
| 复现完整预览流程 | 用隔离的 C 路径：`none` → Unbounded-Net → FlexNodes pool → 独立 VM → 池范围身份授权 → ARM Machine / Kubernetes Node / 网络验收。见 [C 的实测与步骤](FLEXNODE_CLUSTER_PORTABILITY.md#part-2-no-cni-network-plugin-none)。 |
| 换用自管 Cilium 或 Calico | 上游[自管 Cilium 实验](https://github.com/Azure/AKSFlexNode/blob/0573e4324bbf57e3e57dba97c72d2fcb08ce631b/docs/labs/aks-private-cluster-cilium.md)在 `none` 上使用 upstream Cilium + VXLAN，并报告 ARM 注册及网络测试通过；这不是 Azure CNI powered by Cilium。C 没有测试 Calico；通用 BYO CNI 能安装插件，不代表其 Flex 跨节点拓扑已验证或纳入 Learn 支持范围。 |

## Microsoft Learn 参考

- [选择已有 Azure CNI 集群与 no-CNI 示例](https://learn.microsoft.com/en-us/azure/aks/prepare-aks-cluster-for-flex-nodes#create-or-select-an-aks-cluster)
- [Flex 节点网络、两条连通路径与责任分工](https://learn.microsoft.com/en-us/azure/aks/flex-nodes-networking-concepts)
- [Unbounded-Net 与 FlexNodes pool 的官方流程](https://learn.microsoft.com/en-us/azure/aks/configure-flex-nodes-networking)
- [Azure CNI 的 Overlay、Flat 与 IPAM 选项](https://learn.microsoft.com/en-us/azure/aks/concepts-network-cni-overview)
- [BYO CNI 的 IP 规划和支持范围](https://learn.microsoft.com/en-us/azure/aks/use-byo-cni)
- [Flex Nodes 预览支持与共享责任](https://learn.microsoft.com/en-us/azure/aks/flex-nodes-support-policy)
