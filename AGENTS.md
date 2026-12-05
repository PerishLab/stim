# Stim

开始工作前以及交付或关闭 Issue 前，请先阅读权威的 [PerishLab delivery governance](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)。组织级的 Issue、Pull Request 与验收策略由该文档统一拥有；本文件仅保留 `stim` 仓库自身约束，不重复搬运全局政策。

`stim` 是承接 Santi 下游的独立消息产品，负责消息身份、参与者、持久化账本、投递投影与自身 HTTP/CLI 边界；Santi 负责 souls、strands、turns 与 provider 执行。

## Question

如何在不侵入 Santi 运行时数据库与执行内核、也不将能力分散到单一前端 UI 框架的前提下，作为 Santi 下游独立消息产品拥有消息身份、参与者、持久化账本与跨端投递投影，并对外暴露统一的能力边界与交互平面？

## Responsibility

- **产品所有权**：`stim` 负责消息身份、参与者（`stim:` 标签域及其后缀语义）、持久化消息账本、投递投影以及自身的 HTTP/CLI 边界。
- **Crate 职责划分**：`crates/core` 拥有持久化账本与线协议模型，不执行任何网络或 CLI I/O；`crates/cli` 拥有 `stim` 二进制、HTTP 服务端/客户端、配置以及跨主机 Santi 消费端；`apps/web`（`@stim/web`）与 CLI 均作为消费 `stim api` 的展示平面，仅承载交互。
- **目标演进分层**：本仓库朝以下分层演进，全部业务能力在展示平面之下单点实现，并通过单一 API 面暴露：

```
keel                    resource graph / six verbs / trigger / grants / projections
  ^
stim lib                the single implementation of business capability
  ^
stim api                the one surface those capabilities are exposed through
  ^
web | cli | winui | swiftui | ...        display panes, which only carry interaction
```

- **本地服务与发布声明**：`sidecar start --config sidecar.toml` 管理本地服务生命周期，`cargo run --locked -p stim -- service serve` 直接运行同一服务。`plumb.toml` 是产品拥有的发布声明；发布遵循 Plumb 生命周期（`plumb release --help`）并由 wharf 分发，仓库自身不持有发布凭据。

## Invariants

### 展示平面与交互边界

以下约束因结构尚在演进中而以书面契约守护，待形态稳定后再行机械化：

- **CLI 是展示平面，而非特权入口**：CLI 只是最薄、信息损失最小的展示平面，近乎 1:1 映射 `stim api`；Agent 选择 CLI 仅因低损而非私有通道，任何平面均不得绕过 `stim api`。
- **交互统一经由 hooks 层进入**：视图不得自行持有 `fetch`、`EventSource` 或独立事件监听器；面板全部交互能力必须经 hooks 层到达，审计 hooks 即等价于审计全部交互面。
- **禁止仅在单一 UI 框架中可表达的能力**：能力在面板之下一次性定义；web 面板基于 `@perishlab/design` 的 Svelte 绑定只是绑定而非定义，未来的 WinUI 与 SwiftUI 面板消费同一 `stim api`。

### Santi 下游与凭证托管边界

- **Santi 集成边界**：仅通过 Santi 公开的通用下游 API 访问 Santi，严禁打开或推断 Santi 数据库。
- **标签域所有权**：标签域为 `stim:`；Santi 将其视为不透明字符串并仅校验授权下游不越界，唯有 `stim` 解释参与者后缀。双方共享的唯一标识语义限于不透明外部标签与持久化 turn ID。
- **双权限分离与密钥保管**：Santi 下游 bearer 与 Santi 签发的 Stim reply capability（短时效 Ed25519 能力凭证）属于不同权限边界；reply 监听端点仅暴露 reply 路由，且请求字段须与签名声明逐项一致。仅向 Santi 注册下游 token 摘要（digest），reply 签名私钥不进入双方配置库，公钥按 `kid` 在最大能力生命周期内轮换。
- **本地配置与发布物料**：将 `stim.example.toml` 复制为被忽略的 `stim.toml`，并通过其命名的环境变量席位提供 Santi 下游 token。稳定版的变更日志写入 Depot，本仓不自带 release notes。

### 消息与投递语义

- **入站重试与线程绑定**：Human 消息先在本地持久化暂存再调用 Santi ingest；全局唯一 request ID 保证幂等重试，receipt 将 strand ID 绑定到 `stim` 参与者，挂起的歧义 ingest 由独立 worker 重试且绝不阻塞事件回填。
- **游标优先的出站投递**：出站投递以游标回填（cursor backfill）为先，SSE 仅作有损唤醒；启动、重连及每次唤醒均需按游标追平，每批事件与全局游标在同一事务提交。
- **早回复幂等与竞态收敛**：同一 turn 下，显式早回复优先于自动完成（automatic completion）；若早回复先于 ingest receipt 跨主机到达，先持久化挂起并在绑定 strand 的同一事务中物化。

### 变更与环境安全

- 严禁直接在 `main` 提交；必须使用绑定 Issue 的 topic worktree 并通过仓库 guard 落地。
- 未经操作员明确授权，不得部署、发布版本、创建凭据或变更线上服务。

## Non-goals

- 不接管 Santi 的 souls、strands、turns 或 provider 执行，不直接读写或推断 Santi 数据库。
- 不在 `crates/core` 中执行网络、HTTP 或 CLI I/O。
- 不在 web、CLI 或任何原生面板中定义独占业务能力，也不绕过 `stim api` 与 hooks 层直接发起请求或监听。
- 不在仓库中保存明文下游 token、reply 签名私钥、发布凭据或发行说明（release notes）。

## Authorities

- [DESIGN.md](DESIGN.md)：`stim` 与 Santi 的权威边界规范，定义 `Authority split`、`Inbound`、`Outbound` 与 `Early reply` 协议语义。
- [plumb.toml](plumb.toml)：工作区布局席位（`crates/*`、`apps/*`、`.cargo`、`.runseal`）、`[identity]`（`ns = "stim"`）、`[release]` 声明、`[[document]]` 印鉴、`[brand]`（`mode = "views"`）、`[[ectropy.grant]]` 豁免及 `[sidecar]` 声明。
- [Cargo.toml](Cargo.toml) 与 [apps/web/package.json](apps/web/package.json)：Rust 工作区与 `@stim/web` 前端面板的权威清单。
- [stim.example.toml](stim.example.toml)：受跟踪的本地配置模板，运行时需复制为被 git 忽略的 `stim.toml`。

### Gaps

- 分层不变量（CLI 非特权、hooks 唯一交互通道、跨框架能力统一定义）当前为书面契约，尚未全面机械化校验；WinUI 与 SwiftUI 面板尚未落地，当前仅存在 `@stim/web` 与 CLI 两个展示平面。

## Verification

- 仓库必跑检查：
  - `cargo fmt --all --check`
  - `cargo clippy --locked --workspace --all-targets -- -D warnings`
  - `cargo test --locked --workspace`
  - `ectropy .`（errors-only）
  - `runseal :liberte plumb doctor .`（校验文档骨架、引用权威、`affirmed.toml` 印鉴、依赖拓扑与律条无异常）
- 文档变更同步：修改 `AGENTS.md`、`DESIGN.md` 或 `plumb.toml` 权威索引后，须运行 `plumb affirm --write` 更新 `.plumb/affirmed.toml`。

## Exit

所有功能或契约变更均在绑定 Issue 的 topic worktree 完成，不直接触碰 `main`；上述全部必跑检查通过，`.plumb/affirmed.toml` 与当前 `AGENTS.md` / `plumb.toml` 印鉴一致，且提交通过仓库 `plumb guard` 校验。
