# K8s 云原生监控告警与日志分析平台

> 面向单节点 8G 低配环境的 Kubernetes 可观测性平台。指标、告警、日志、可视化四条数据链路全部落地，并通过 GitLab CI 配置校验 + Argo CD GitOps 实现配置即代码与漂移自愈。

## 一、解决什么问题

搭建一套完整的 K8s 可观测平台，需要解决三个问题：

1. **看得见** —— 节点和 Pod 的指标、日志能集中采集和查询
2. **通知到** —— 异常发生时按严重程度分级通知，而不是所有告警一视同仁地刷屏
3. **管得住** —— 配置改动有校验、有版本、能自动同步，手改集群配置会被自动纠正

本项目的核心不是"装了多少组件"，而是**在资源受限环境下的工程取舍**：不装 Logstash（Filebeat 直写 ES）、不上 Kafka/Thanos（单节点没必要）、不用 Prometheus Operator（手动部署复用旧配置）。

## 二、整体架构

```
指标链路   node-exporter / kube-state-metrics → Prometheus → Alertmanager → 钉钉群
日志链路   容器日志 → Filebeat → Elasticsearch → Kibana
配置链路   GitLab → GitLab CI(4 job 校验) → Argo CD → K8s 集群(漂移自愈)
可视化     Prometheus 数据 → Grafana 大盘(5 panel)
```

三条数据链路 + 一条配置链路，覆盖"发现问题 → 定位问题 → 配置可靠"的完整闭环。

## 三、目录结构

```
.
├── .gitlab-ci.yml                    # CI 校验流水线（shell executor）
├── .yamllint                         # YAML 检查规则
├── charts/observability-config/      # 配置层 Helm Chart（受 Argo CD 管理）
│   ├── rules/                        # 14 条告警规则（node 5 + pod 9）
│   ├── templates/                    # 规则 ConfigMap / Alertmanager / Filebeat 配置
│   └── files/dingtalk.tmpl           # P0/P1/P2 分级钉钉消息模板
├── deploy/monitoring/                # 监控组件部署清单（手动 apply）
│   ├── 00-namespace-rbac.yaml
│   ├── 01-prometheus.yaml
│   ├── 02-alertmanager.yaml
│   ├── 03-exporters.yaml
│   └── 04-grafana.yaml               # Grafana + 数据源 + 预置大盘
├── deploy/logging/                   # 日志组件部署清单（手动 apply）
│   ├── 00-elasticsearch.yaml
│   ├── 01-kibana.yaml
│   └── 02-filebeat.yaml
└── argocd/                           # GitOps 配置
    ├── project.yaml                  # AppProject：最小权限边界
    ├── application.yaml              # Application：selfHeal + prune
    └── values-lowspec.yaml
```

**设计约定**：组件部署（Deployment/DaemonSet）手动 apply，配置（告警规则、路由、Filebeat 配置）通过 Helm Chart 交给 Argo CD 管理。这样组件升降级不受 GitOps 干扰，而配置改动有版本、有校验、能自愈。

## 四、部署顺序

前置：3 节点 K8s 集群（148/149/150），每节点执行 `sysctl -w vm.max_map_count=262144`（ES 硬性要求）。

```bash
# 1. 监控组件
kubectl apply -f deploy/monitoring/

# 2. 日志组件（等 ES ready 后再装 Filebeat）
kubectl apply -f deploy/logging/00-elasticsearch.yaml
kubectl -n monitoring rollout status deploy/elasticsearch
kubectl apply -f deploy/logging/01-kibana.yaml
kubectl apply -f deploy/logging/02-filebeat.yaml

# 3. GitOps（AppProject + Application，私有仓库用 Deploy Token）
kubectl apply -n argocd -f argocd/
```

## 五、访问入口

| 组件 | 地址 | 账号 |
|------|------|------|
| Grafana | http://<节点IP>:30000 | admin / Secret `grafana-admin` |
| Prometheus | http://<节点IP>:30090 | — |
| Alertmanager | http://<节点IP>:30093 | — |
| Kibana | http://<节点IP>:30601 | — |

钉钉 webhook 等敏感值不写入 Git，通过集群 Secret + `--set` 占位符注入。

## 六、验证结果

| 项目 | 结果 |
|------|------|
| 告警规则 | 14 条（node 5 + pod 9），`promtool check rules` 全通过 |
| CI 流水线 | 4 job，`helm:lint` / `promtool:check-rules` / `render:assert` 全绿 |
| 告警通知 | P0 告警经钉钉适配器真实推送到群 |
| GitOps 漂移自愈 | 篡改 ConfigMap 已有 key 后，4 秒内自动恢复为 Git 版本 |
| 日志采集 | ES 集群 green，`filebeat-2026.12.05` 索引 268 条文档 |
| Grafana 大盘 | 5 panel 全部出图（CPU / 内存 / 在线节点 3 / Pod 33 / 网络速率） |
| 资源占用 | master 节点内存 1.64G / 7.47G（约 22%），CPU 5% |

## 七、关键排障记录

**1. 告警发不出 —— `br_netfilter` 未加载导致同节点 DNS 超时**
现象很诡异：跨节点 DNS 正常，但同节点 Pod 经 Service IP 访问超时。原因是三节点都没加载 `br_netfilter`，网桥流量不过 iptables，DNAT 失效。修复：`/etc/modules-load.d/k8s.conf` 加 `br_netfilter`，`/etc/sysctl.d/k8s.conf` 设 `bridge-nf-call-iptables=1`，`modprobe` + `sysctl --system` 后告警恢复。

**2. Kibana readiness 探针持续失败**
首次启动 100 秒仍 `connection refused`，查看日志发现卡在 saved objects migrations，属于低配环境初始化慢，不是故障。等待后 rollout 成功，ES 从 yellow 转 green。

**3. Argo CD 漂移验证**
`kubectl patch` 新增的 key 不会被检测（server-side diff 只管 Application 管理的字段），要改 ConfigMap 里已有的 key 才能触发自愈。

## 八、技术取舍（低配环境）

- **不装 Logstash** —— Filebeat 直接写 ES，省约 500Mi
- **ES 单节点 512m heap + 副本 0** —— 否则单节点集群一直 yellow
- **不用 Prometheus Operator** —— 手动部署复用旧配置，避免额外资源开销
- **emptyDir 而非 PVC** —— 无 storageClass，简历项目不需要持久化
- **GitLab Runner 用 shell executor** —— 避免 docker executor 干扰 K8s containerd
