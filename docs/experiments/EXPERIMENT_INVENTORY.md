# 实验清单

这是 [优化 14.3 GB 模型以适应 8 GB 机器](../OPTIMIZATION_JOURNEY.md) 背后的精选实验与决策索引。它记录了哪些方案已上线、哪些仅在特定条件下有效、哪些失败、哪些被更严格的验证门禁后来推翻，以及哪些项目从未尝试过。

大多数读者应从上述文章开始阅读。使用本清单可查找特定实验的变体、对照组、测量结果和最终处置。这些条目属于设计考古记录，而非独立的复现包。原始日志、追踪记录、工作计划和项目状态文档不属于本精选记录的一部分。

配套的 [实现参考台账](../IMPLEMENTATION_REFERENCES.md) 记录了对本项目产生实质性影响的外部模型实现、论文、内核和系统，包括为被否决路径提供依据的来源。

## 如何阅读本清单

每个实验都有稳定的 ID 和详细摘要。摘要说明假设、变体、测量证据、适用时的后续推翻、最终处置和可复用经验。

| 处置 | 含义 |
| --- | --- |
| 生产 | 在默认运行时或冻结的 M2 参考配置中保留。 |
| 条件性 | 仅在指定的主机、工作负载、标志或内存预算下有效。 |
| 已否决 | 经过测量但未采用。 |
| 正确性修复 | 为获得有效输出所必需，与速度无关。 |
| 推翻否决 | 更严格的验证门禁使早期否决失效；后续候选方案已上线。 |
| 范围决策 | 有意未尝试。 |
| 未执行假设 | 有合理想法但未完成运行时验证门禁。 |

## 摘要中使用的术语

常用缩写：**cb1/cb2** 为第一和第二阶段命令缓冲区；**TG** 为线程组；**SIMDgroup** 为 Metal 的锁步执行组；**GEMV** 为矩阵-向量乘法；**QMM** 为量化矩阵乘法；**MPP** 为 Apple 的 Metal Performance Primitives 张量路径；**GQA** 为分组查询注意力；**SWA** 为滑动窗口注意力；**PSO** 为管线状态对象；**TTFT** 为首 token 时间；**RSS** 为常驻内存大小；**NLL** 为负对数似然。参见 [系统设计](../SYSTEM_DESIGN.md) 了解这些组件的组合方式。

## 摘要总览

| 领域 | 摘要 | 条目数 |
| --- | --- | ---: |
| 模型安装与专家 I/O | [远程重打包、`pread`、提示、压缩与推测性 I/O](summaries/01-model-install-and-expert-io.md) | 10 |
| 解码 MoE、INT4 与路由器 | [持久化 MoE、向量化、路由器与被否决的几何结构](summaries/02-decode-moe-int4-and-router.md) | 18 |
| 专家缓存与布局 | [替换策略、容量、预测与磁盘布局](summaries/03-expert-cache-prediction-and-layout.md) | 9 |
| RDADVISE | [从短期收益到长上下文否决的完整轨迹](summaries/04-rdadvise.md) | 7 |
| 注意力与 KV 缓存 | [分离注意力、MLX 几何结构、K4/V4 与 FP16 环形缓冲区](summaries/05-attention-and-kv-cache.md) | 14 |
| 预填充 | [分块、MPP、路由 MoE、重叠、注意力与分配实验](summaries/06-prefill.md) | 17 |
| 融合与编排 | [定向融合、头部变体、队列与同步](summaries/07-fusions-head-and-orchestration.md) | 15 |
| 采样与输出 | [Gumbel 采样、分词器缓存与反分词](summaries/08-sampling-tokenization-and-output.md) | 4 |
| 验证方法论 | [误否决、留出集、热状态与基准测试工件](summaries/09-validation-and-measurement-lessons.md) | 9 |
| **总计** | | **103** |

## 全部 103 个实验

### 模型安装与专家 I/O

| 实验 | 关键证据 | 处置 |
| --- | --- | --- |
| [IO-01](summaries/01-model-install-and-expert-io.md#io-01) — `mmap` 与 `pread` 对比 | 冷专家：9.88 毫秒对比 2.79 毫秒；完整模拟 0.50 对比 3.97 tok/s。 | 生产；并行有界 `pread`。 |
| [IO-02](summaries/01-model-install-and-expert-io.md#io-02) — 并行读取与合并 | 两个阶段约为 1.13 到 2.08 到 2.13 tok/s。 | 生产。 |
| [IO-03](summaries/01-model-install-and-expert-io.md#io-03) — Darwin 文件提示 | `F_RDAHEAD=0` 和 `F_NOCACHE` 中性；RDADVISE 探测有前景。 | 已否决；RDADVISE 单独设门禁。 |
| [IO-04](summaries/01-model-install-and-expert-io.md#io-04) — 专用 I/O 执行器 | 最佳执行器 8.59 毫秒对比现有 8.42 毫秒。 | 已否决。 |
| [IO-05](summaries/01-model-install-and-expert-io.md#io-05) — 自定义 I/O 工作线程池 | 重复的四工作线程组合结果参差不齐。 | 已否决；保留常规并行未命中读取。 |
| [IO-06](summaries/01-model-install-and-expert-io.md#io-06) — `mlock` | 恢复 0 毫秒；跳过流式恢复 12-14 毫秒。 | 已否决；是争用而非驱逐。 |
| [IO-07](summaries/01-model-install-and-expert-io.md#io-07) — 专家压缩 | Zstandard 约 10%；LZ4 0.06%。 | 已否决。 |
| [IO-08](summaries/01-model-install-and-expert-io.md#io-08) — 推测性读取 | 探测达到 10.63 GB/s；解码从 4.937 降至 4.742 tok/s。 | 已否决。 |
| [IO-09](summaries/01-model-install-and-expert-io.md#io-09) — MTLIO | 热态 13.1-13.3 GB/s；仅 5.4-7.5% 的未命中完全预热。 | 运行时已否决。 |
| [IO-10](summaries/01-model-install-and-expert-io.md#io-10) — 远程流式重打包 | 14,952,958,284 字节，229 个范围，524,288 字节堆边界。 | 生产。 |

### 解码 MoE、INT4 与路由器

| 实验 | 关键证据 | 处置 |
| --- | --- | --- |
| [DEC-01](summaries/02-decode-moe-int4-and-router.md#dec-01) — 每行一个 SIMDgroup | 捆绑的行 SIMD 和更宽的 MoE-TG 阶段：2.131 到 2.188 tok/s。 | 生产；贡献未单独隔离。 |
| [DEC-02](summaries/02-decode-moe-int4-and-router.md#dec-02) — 协作式 MoE 行 | cb2 约 230 到 527 毫秒。 | 已否决。 |
| [DEC-03](summaries/02-decode-moe-int4-and-router.md#dec-03) — 持久化多 TG MoE | cb2 239 到 60 毫秒；2.188 到 3.313 tok/s。 | 生产。 |
| [DEC-04](summaries/02-decode-moe-int4-and-router.md#dec-04) — 初始 16 槽缓存 | I/O 166 到 88 毫秒；3.313 到 4.261 tok/s。 | 生产；16 槽容量。 |
| [DEC-05](summaries/02-decode-moe-int4-and-router.md#dec-05) — 共享 MLP/I/O 重叠 | cb2 62 到 48 毫秒；4.404 到 4.736 tok/s。 | 生产。 |
| [DEC-06](summaries/02-decode-moe-int4-and-router.md#dec-06) — MoE INT4 向量化 | 路由 GPU 36.5 到 31.3 毫秒。 | 生产。 |
| [DEC-07](summaries/02-decode-moe-int4-and-router.md#dec-07) — 独立 INT4 向量化 | 不安全的 `uint` 导致活跃偏移失败；修正后头部 21.5 到 16 毫秒。 | 生产；修正后的活跃偏移路径。 |
| [DEC-08](summaries/02-decode-moe-int4-and-router.md#dec-08) — 多 TG 路由器 | cb1 约 50 到 44 毫秒。 | 生产。 |
| [DEC-09](summaries/02-decode-moe-int4-and-router.md#dec-09) — 并行 top-k 选择器 | 36.94 对比 18.86 微秒。 | 已否决。 |
| [DEC-10](summaries/02-decode-moe-int4-and-router.md#dec-10) — Gate/up 融合 | 5.378 对比 5.266 tok/s；八行胜出。 | 生产。 |
| [DEC-11](summaries/02-decode-moe-int4-and-router.md#dec-11) — 阶段 2 加归约 | 节省约 19 微秒；移除中间结果。 | 生产。 |
| [DEC-12](summaries/02-decode-moe-int4-and-router.md#dec-12) — 阶段 1 配对行 | 207-212 对比 194-196 微秒。 | 已否决。 |
| [DEC-13](summaries/02-decode-moe-int4-and-router.md#dec-13) — 阶段 1 `u16` 加载 | 5.961 到 5.973 tok/s。 | 生产；小幅提升。 |
| [DEC-14](summaries/02-decode-moe-int4-and-router.md#dec-14) — 阶段 2 d2/d2p/d4 | 端到端结果参差；目标仅 5.70 毫秒/token。 | 已否决；默认不变。 |
| [DEC-15](summaries/02-decode-moe-int4-and-router.md#dec-15) — 组求和复用 | 早期 454.05 到 420.53 微秒的结果在包装器中反转至 309.98 对比 348.83。 | 已否决。 |
| [DEC-16](summaries/02-decode-moe-int4-and-router.md#dec-16) — 自适应几何结构 | 一个合成状态胜出；真实行结果参差。 | 已否决。 |
| [DEC-17](summaries/02-decode-moe-int4-and-router.md#dec-17) — 渐进式执行 | 修正后的 1K/256 从 4.799 降至 4.648 tok/s。 | 已否决。 |
| [DEC-18](summaries/02-decode-moe-int4-and-router.md#dec-18) — 命中优先拆分 | 强制相同 ID 时 5.169 对比 4.518 tok/s。 | 生产。 |

### 专家缓存、预测与布局

| 实验 | 关键证据 | 处置 |
| --- | --- | --- |
| [CACHE-01](summaries/03-expert-cache-prediction-and-layout.md#cache-01) — LRU 到 LFU | I/O 72.6 到 64.8 毫秒；5.476 到 5.631 tok/s。 | 生产。 |
| [CACHE-02](summaries/03-expert-cache-prediction-and-layout.md#cache-02) — 窗口化 LFU | 未命中略减；两个真实解码提示词中性或参差。 | 已否决。 |
| [CACHE-03](summaries/03-expert-cache-prediction-and-layout.md#cache-03) — 24/32 槽 | 重放命中率更高，代价约 +769 MiB/+1.54 GiB；实时 32 槽运行使主机过载。 | 条件性；需额外内存。 |
| [CACHE-04](summaries/03-expert-cache-prediction-and-layout.md#cache-04) — 异构分配 | 精确动态规划在留出集上失败。 | 已否决。 |
| [CACHE-05](summaries/03-expert-cache-prediction-and-layout.md#cache-05) — 跨层预测器 | Jaccard 0.039；复制命中 7%。 | 已否决；运行时前证据。 |
| [CACHE-06](summaries/03-expert-cache-prediction-and-layout.md#cache-06) — Markov 预取 | 平坦/负面；后续行崩溃且无法保证正确性。 | 已否决。 |
| [CACHE-07](summaries/03-expert-cache-prediction-and-layout.md#cache-07) — 偏移读取顺序 | 首次胜出未能复现。 | 已否决。 |
| [CACHE-08](summaries/03-expert-cache-prediction-and-layout.md#cache-08) — 紧凑布局 | 自然文本 +3.61%；近 4K 解码 -16.1% 且预填充更差。 | 已否决。 |
| [CACHE-09](summaries/03-expert-cache-prediction-and-layout.md#cache-09) — APFS 预分配 | 观察到碎片化；候选方案未构建。 | 未执行假设。 |

### RDADVISE

| 实验 | 关键证据 | 处置 |
| --- | --- | --- |
| [RAD-01](summaries/04-rdadvise.md#rad-01) — 初始仅未命中信号 | 首次真实解码改进有合理迹象。 | 条件性；初步信号。 |
| [RAD-02](summaries/04-rdadvise.md#rad-02) — 重复短门禁 | 5.176 到 5.449 tok/s；I/O 87.4 到 72.2 毫秒。 | 条件性；临时上线后移除。 |
| [RAD-03](summaries/04-rdadvise.md#rad-03) — 建议上限 | 建议调用减少，按需 I/O 增加。 | 已否决。 |
| [RAD-04](summaries/04-rdadvise.md#rad-04) — I/O 路径中的建议 | 6.432 到 6.093 tok/s。 | 已否决。 |
| [RAD-05](summaries/04-rdadvise.md#rad-05) — 长上下文策略 | 无界 2.334；有界 4.966 tok/s，但有界在 512 时失败。 | 已否决；静态默认策略。 |
| [RAD-06](summaries/04-rdadvise.md#rad-06) — 自适应策略 | 部分状态胜出，无稳定规则。 | 已否决；保留可选启用。 |
| [RAD-07](summaries/04-rdadvise.md#rad-07) — 异步重叠 | 1K/256 上 4.863 到 5.300 tok/s。 | 条件性；生产默认关闭。 |

### 注意力与 KV 缓存

| 实验 | 关键证据 | 处置 |
| --- | --- | --- |
| [KV-01](summaries/05-attention-and-kv-cache.md#kv-01) — 分离 KV 注意力 | SWA 约 3.3 倍；完整 4K 约 4.1 倍（单独隔离）。 | 生产。 |
| [KV-02](summaries/05-attention-and-kv-cache.md#kv-02) — GQA 感知 SWA | 单独隔离的 SWA 胜出。 | 生产。 |
| [KV-03](summaries/05-attention-and-kv-cache.md#kv-03) — 完整 GQA A3 | 1024 时 +21.2%，4096 时 -54.6%。 | 已否决。 |
| [KV-04](summaries/05-attention-and-kv-cache.md#kv-04) — A4 局部变体 | 三个 1024 胜出在 4096 时变为中性/更慢；TG 宽度失败。 | 已否决。 |
| [KV-05](summaries/05-attention-and-kv-cache.md#kv-05) — MLX 几何结构 v1 | 单独隔离 65-68% 胜出，随后强制前缀失败并被移除。 | 已否决；精确拆分仍为生产。 |
| [KV-06](summaries/05-attention-and-kv-cache.md#kv-06) — MLX 几何结构 v2 | 单独隔离 71-74% 且早期路径 +1.30-1.59%；指令检查点质量门禁失败。 | 指令检查点已否决；精确拆分为生产。 |
| [KV-07](summaries/05-attention-and-kv-cache.md#kv-07) — 紧凑 K4/V4 注意力 | 拆分优于紧凑单遍但仍