# projects

计算机科学基础产出：项目索引。学习计划见 [backend](https://github.com/duyupeng36/backend) 的 README（「主线项目一览」与各月「交付」），本仓只做索引：每个项目的仓库地址、状态、收官标准。

> 状态口径（2026-12-23 核对）：
> - **未开始**：GitHub 上已建仓，但只有初始提交和 MIT License，没有任何源码；
> - **未建仓**：GitHub 上尚无同名仓库，仓库链接不存在；
> - 状态与阶段不手工维护，以子仓的 tag 为准——每次里程碑打 tag（`v0.x` / `v1.0`），索引里的「当前版本」列填最新 tag。

## 索引

### Phase 1 · 计算机基础 + C++（M1–M12）

| # | 项目 | 仓库 | 时间 | 技术点 | 收官标准 | 状态 | 当前版本 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | mini-kv | [mini-kv](https://github.com/duyupeng36/mini-kv) | M2–M7 | C++23、哈希表、跳表、B+ 树、WAL、并发、CMake/CI | `v1.0` tag + 压测/恢复测试报告 | 未开始 | 无 |
| 2 | user-tcpip | [user-tcpip](https://github.com/duyupeng36/user-tcpip) | M10 | TUN/TAP 或原始套接字、ARP/IP/ICMP、简化 TCP、HTTP | `curl` 能访问自研 HTTP demo | 未开始 | 无 |
| 3 | mini-db | [mini-db](https://github.com/duyupeng36/mini-db) | M11–M12 | B+ 树、缓冲池（LRU）、WAL、MVCC 或两阶段锁、SQL 解析 | 跑通 SQL 逻辑测试集 | 未开始 | 无 |

### Phase 2 · Golang 后端技术栈（M13–M30）

| # | 项目 | 仓库 | 时间 | 技术点 | 收官标准 | 状态 | 当前版本 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4 | url-shortener-pro | 待建仓（计划名 `url-shortener-pro`） | M16–M19 | Go、MySQL、Redis、MQ、Docker | Compose 一键起 + 压测报告 | 未建仓 | — |
| 5 | microservice-platform | 待建仓（计划名 `microservice-platform`） | M20–M22 | gRPC、注册发现、分布式事务、链路追踪 | 故障注入报告 + 完整业务链路 | 未建仓 | — |
| 6 | distributed-kv / observability | 待建仓（计划名 `distributed-kv` 或 `observability-platform`） | M23–M26 | Raft、分片、K8s、可观测 | 节点宕机自动切换 / 可观测三件套落地 | 未建仓 | — |

### 阶段性小项目

计划里单月交付、不属于 6 个主线项目的产出。放独立仓还是放进 `06-exercises`，建仓时再定，定了回填本表。

| 项目 | 计划时间 | 交付 | 计划出处 |
| --- | --- | --- | --- |
| `vec` 类 + C++ 基础练习集 | M1 | 字符串处理（`std::string_view`/`std::format`）+ `vec` 类 + 单元测试 | backend README「M1」 |
| `my-stl` 容器库 | M5 | `list`/`stack`/`queue`/`hash_map`，与 STL 对比的 benchmark | backend README「M5」 |
| 迷你协程/用户态调度器 | M9 | ucontext 或手写汇编切换 | backend README「M9」 |
| 并发爬虫/下载器 | M14 | 限速、断点续传、取消 + 数据竞争排查报告 | backend README「M14」 |
| 手写 Raft 共识库 | M23 | 选举 + 日志复制，先单机模拟多节点；通过 Raft 论文的场景自测用例 | backend README「M23」 |

## 已建仓项目的里程碑

拆自 backend README 各月「交付」。每完成一项，在子仓打对应 tag，并更新上表「状态」「当前版本」。

### mini-kv（M2–M7）

| 里程碑 | 计划时间 | 交付 | 对应知识 |
| --- | --- | --- | --- |
| v0.1 | M2 | `get/set/del` 内存版 KV（哈希表 + 链地址法），带 Benchmark 脚本 | 类与对象、拷贝控制、RAII、STL 容器 |
| v0.2 | M3 | 自实现跳表作为索引 + 迭代器接口；C++ 模板版序列化器（`std::format`）；用 ranges/concepts 重构一处接口 | 移动语义、模板与 concepts、ranges |
| v0.3 | M4 | WAL + 崩溃恢复；并发读写（读写锁）；CI（编译 + 测试 + sanitizer） | 并发原语、CMake 工程化、ASan/TSan |
| v0.4 | M6 | 索引替换为自研 B+ 树（分裂/合并/范围查询） | 树与堆 |
| v1.0 | M7 | 发布：单线程 QPS、并发吞吐、崩溃恢复正确性测试的性能报告；一篇「我如何设计一个 KV 存储」长文 | 复杂度分析、算法设计 |
| Go 版 KV | M13–M15 | 用 Go 重写网络版（TCP 协议 + 并发 handler）；压测 + 火焰图优化，写出「性能优化实录」 | Go 并发、runtime、性能分析 |

> 计划里写的名字是 `mini-kv-cpp`，实际仓库名是 `mini-kv`，以仓库名为准。Go 版 KV 归属哪个仓库（M13–M15）未定，定了补进索引。

### user-tcpip（M10）

| 里程碑 | 交付 |
| --- | --- |
| 协议栈 | ARP + IP + ICMP + 简化 TCP（握手、seq/ack、超时重传） |
| 演示 | 一个能响应 `curl` 的 HTTP demo |

### mini-db（M11–M12）

| 里程碑 | 计划时间 | 交付 | 对应知识 |
| --- | --- | --- | --- |
| 存储引擎 | M11 | B+ 树存储引擎（页管理、缓冲池 + LRU 替换）+ 记录序列化 | 页与槽页、索引、查询执行 |
| 收官 | M12 | MVCC 或简单两阶段锁 + WAL 崩溃恢复 + 迷你 SQL 解析（`CREATE/INSERT/SELECT WHERE`）；跑通 SQL 逻辑测试集 | 事务、隔离级别、日志与恢复 |

Phase 1 毕业验收（M12 末）：三个项目代码整洁、文档完整、有演示视频/动图。

## 使用

本仓不含项目源码，`mini-kv/`、`user-tcpip/`、`mini-db/` 三个子目录是独立仓库，由 [manifest](https://github.com/duyupeng36/manifest) 的 `default.xml` 定义。

- 本仓单独 `git clone` 后，这三个子目录为空，各子仓需另行克隆到对应目录（本仓的 `.gitignore` 已忽略它们，不会误提交）：

  ```sh
  git clone https://github.com/duyupeng36/projects.git 04-projects
  cd 04-projects
  git clone https://github.com/duyupeng36/mini-kv.git
  git clone https://github.com/duyupeng36/user-tcpip.git
  git clone https://github.com/duyupeng36/mini-db.git
  ```

- 用 `repo` 一并检出：manifest 仓库的 README 记录了已实测通过的 `repo init` 命令（`REPO_URL=https://github.com/GerritCodeReview/git-repo repo init -u https://github.com/duyupeng36/manifest.git -b br_backend_master --no-repo-verify`）。注意 manifest 默认分支 `master` 上的 `default.xml` 是过期版本，必须指定 `br_*` 分支；`repo sync` 的可靠性尚未验证。

## 命名差异

backend README 与实际仓库不一致之处，以实际仓库为准（仅记录，README 本身未改）：

| backend README | 实际 |
| --- | --- |
| `03-blog/`、`05-resources/` | 目录是 `03-blogs/`、`07-resources/` |
| `01-notes/` 下 11 个模块目录 | 实际 7 个笔记子仓（`01-modern-c` … `07-database-systems`），无 `01-cpp/`、`02-dsa/` |
| `mini-kv-cpp` | 仓库名 `mini-kv` |
| `AGENTS.md`、`.vscode/settings.json` | backend 仓库中不存在 |
