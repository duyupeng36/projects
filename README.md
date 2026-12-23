# projects

计算机科学基础产出：项目索引。学习计划见 [backend](https://github.com/duyupeng36/backend) 的 README（「主线项目一览」与各月「交付」），本仓只做索引：每个项目的仓库地址、状态、收官标准。

> 状态口径（2026-12-23 核对）：
> - **未开始**：GitHub 上已建仓，但只有初始提交和 MIT License，没有任何源码；
> - **未建仓**：GitHub 上尚无同名仓库，仓库链接不存在；
> - 状态与阶段不手工维护，以子仓的 tag 为准——每次里程碑打 tag（`v0.x` / `v1.0`），索引里的「当前版本」列填最新 tag。

## 索引

### Phase 1 · 计算机基础（M1–M20）

| # | 项目 | 仓库 | 时间 | 技术点 | 收官标准 | 状态 | 当前版本 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | mini-kv | [mini-kv](https://github.com/duyupeng36/mini-kv) | M8–M12 | C++23、哈希表、跳表、并发读写、CMake/CI | `v1.0` tag + 并发压测报告（内存版，不含持久化） | 未开始 | 无 |
| 2 | user-tcpip | [user-tcpip](https://github.com/duyupeng36/user-tcpip) | M17–M18 | TUN/TAP 或原始套接字、ARP/IP/ICMP、简化 TCP、HTTP | `curl` 能访问自研 HTTP demo | 未开始 | 无 |
| 3 | mini-db | [mini-db](https://github.com/duyupeng36/mini-db) | M19–M20 | B+ 树、缓冲池（LRU）、WAL、MVCC 或两阶段锁、SQL 解析 | 跑通 SQL 逻辑测试集 | 未开始 | 无 |

### Phase 2 · Golang 后端开发工程师（M21–M36）

| # | 项目 | 仓库 | 时间 | 技术点 | 收官标准 | 状态 | 当前版本 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4 | url-shortener-pro | 待建仓（计划名 `url-shortener-pro`） | M24–M27 | Go、MySQL、Redis、MQ、Docker | Compose 一键起 + 压测报告 | 未建仓 | — |
| 5 | microservice-platform | 待建仓（计划名 `microservice-platform`） | M28–M30 | gRPC、注册发现、分布式事务三种模式、链路追踪 | 故障注入报告 + 完整业务链路 | 未建仓 | — |
| 6 | distributed-kv | 待建仓（计划名 `distributed-kv`） | M31–M33 | Raft、分片、quorum、K8s、可观测 | 节点宕机自动切换 + K8s 滚动更新 + 可观测看板 | 未建仓 | — |

### 阶段性小项目

计划里单月交付、不属于 6 个主线项目的产出。放独立仓还是放进 `06-exercises`，建仓时再定，定了回填本表。

| 项目 | 计划时间 | 交付 | 计划出处 |
| --- | --- | --- | --- |
| C 容器库 v1.0（`dynarray`/`list`/`stack`/`queue`/`hashmap`/`heap`/跳表/B+ 树） | M3–M7 | 纯 C 实现数据结构第一遍，含跳表、B+ 树、图算法、DP；**接口约定：`void*` 泛型 + 调用方传入比较/析构回调**；统一接口 + Makefile + 测试 + benchmark | backend README「M3–M7」 |
| `vec` 类 + C++ 基础练习集 | M8 | 把 M7 的 C 容器库用 C++ 重写第一版（RAII + 拷贝控制）+ `vec` 类 + 单元测试 | backend README「M8」 |
| `my-stl` C++ 容器库 | M12 | 数据结构第二遍（独立成月）：线性结构 + 哈希表 + 跳表 + AVL + B+ 树 + LRU，模板 + concepts + 迭代器 + allocator 重写，与 `void*` 版和 STL 三方对比的 benchmark | backend README「M12」 |
| 迷你协程/用户态调度器 | M15 | ucontext 或手写汇编切换 | backend README「M15」 |
| epoll 并发 echo server | M16 | 与多线程版对比性能与复杂度 | backend README「M16」 |
| 并发爬虫/下载器 | M22 | 限速、断点续传、取消 + 数据竞争排查报告 | backend README「M22」 |
| 手写 Raft 共识库 | M31 | 选举 + 日志复制 + 持久化，先单机模拟多节点；通过 Raft 论文的场景自测用例 | backend README「M31」 |

## 已建仓项目的里程碑

拆自 backend README 各月「交付」。每完成一项，在子仓打对应 tag，并更新上表「状态」「当前版本」。

### mini-kv（M8–M12，内存版）

| 里程碑 | 计划时间 | 交付 | 对应知识 |
| --- | --- | --- | --- |
| v0.1 | M8 | 在 C++ 版哈希表上实现 `get/set/del` 内存版 KV + Benchmark 脚本 | C++ 基础、RAII、拷贝控制 |
| v0.2 | M9 | 自实现跳表作为索引 + 迭代器接口；C++ 模板版序列化器（`std::format`）；用 ranges/concepts 重构一处接口 | 现代 C++、移动语义、模板与 concepts |
| v0.3 | M10 | 并发读写（读写锁）+ 正确性测试 | C++ 并发原语 |
| v0.4 | M11 | CMake 化 + GoogleTest 覆盖核心路径 + CI 绿灯 | CMake 工程化、sanitizer |
| v1.0 | M12 | 发布：单线程 QPS 与并发吞吐的压测报告 + 一篇「我如何设计一个 KV 存储」长文 | 数据结构第二遍 + 综合收官 |
| Go 版 KV | M21–M22 | 用 Go 重写网络版（TCP 协议 + 并发 handler）；压测 + 火焰图优化，写出「性能优化实录」 | Go 并发、runtime、性能分析 |

> 计划原名 `mini-kv-cpp`，实际仓库名 `mini-kv`，以仓库名为准。**本项目只做内存版**：WAL + 崩溃恢复 + B+ 树索引由 mini-db 在 M19–M20 承载，避免重复实现，也避开「未学文件系统先写崩溃恢复」的依赖倒置。Go 版 KV 归属哪个仓库（M21–M22）未定，定了补进索引。

### user-tcpip（M17–M18）

| 里程碑 | 计划时间 | 交付 |
| --- | --- | --- |
| 协议栈 | M17 | 在 TUN/TAP 或原始套接字上实现 ARP + IP + ICMP + 简化 TCP（握手、seq/ack、超时重传） |
| 演示 | M18 | 一个能响应 `curl` 的 HTTP demo + 抓包验证笔记 |

### mini-db（M19–M20）

| 里程碑 | 计划时间 | 交付 | 对应知识 |
| --- | --- | --- | --- |
| 存储引擎 | M19 | B+ 树存储引擎（页管理、缓冲池 + LRU 替换）+ 记录序列化 | 页与槽页、索引、缓冲池 |
| 收官 | M20 | B+ 树存储引擎 + WAL 崩溃恢复 + MVCC 或简单两阶段锁 + 迷你 SQL 解析（`CREATE/INSERT/SELECT WHERE`）；跑通 SQL 逻辑测试集 | 事务、隔离级别、日志与恢复；**承接 mini-kv 未做的持久化能力** |

Phase 1 毕业验收（M20 末）：三个项目代码整洁、文档完整、有演示视频/动图。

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

## 命名与排期口径

2026-12-23 起 backend 的 README 已与实际仓库对齐，本索引与之同步：

- 项目名以**实际仓库名**为准：`mini-kv`（计划原名 `mini-kv-cpp`）、`user-tcpip`、`mini-db`；
- 排期口径（36 个月 / 3 年）：Phase 1 = M1–M20（C → 数据结构与算法 → C++ → 计组 → 操作系统 → 网络 → 数据库），Phase 2 = M21–M36（Golang 后端开发工程师）；
- 数据结构学两遍：M3–M7（5 个月）用 C 实现（强化 C），**M12 整月**用 C++ 再实现（强化 C++）；mini-kv 因此落在 M8–M12；
- 3 年是硬上限，不顺延；落后只能靠月度缓冲与砍范围吸收（见 backend README「目标与时间盒」）；
- `03-blogs/`、`07-resources/` 与 `01-notes/` 下 7 个笔记子仓，README 的目录树已按实际布局书写。
