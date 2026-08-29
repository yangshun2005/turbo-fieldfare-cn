# 贡献基准测试结果

TurboFieldfare 的社区基准测试使用三个对话式生成案例：一个简短解释、一个中等设计评审和一个长文档综合。这些案例涉及不同的提示长度，并要求生成连贯的文本直至模型回合结束。重复的校准提示不能作为有效的速度结果，因为重复的专家选择可能使解码速度人为加快。

提交的测量结果列在[社区结果](#社区结果)下。

固定的提示位于 [`benchmark-prompts/real-generation-v1/`](benchmark-prompts/real-generation-v1)。运行使用应用默认采样参数并固定随机种子：温度 `0.2`，Top-K `64`，Top-P `0.95`，4,096 token 上下文，最多生成 1,024 个 token。

## 准备 Mac

按照 [README 说明](../README.md#命令行界面) 安装模型，将笔记本电脑连接电源，关闭低电量模式，退出其他占用资源的应用，并构建发布版 CLI：

```bash
swift build -c release --product TurboFieldfareCLI
```

确认没有其他模型进程在运行：

```bash
pgrep -fl 'TurboFieldfareServer|TurboFieldfareMac|TurboFieldfareDecodeService|TurboFieldfareCLI|TurboFieldfarePackageTests|swiftpm-testing-helper|mlx_lm|mlx-lm'
```

仅当该命令无任何输出时才继续。

## 记录机器信息

```bash
mkdir -p benchmark-results/system benchmark-results/warmup benchmark-results/measured
{
  git status --short
  git rev-parse HEAD
  sw_vers
  swift --version
  system_profiler SPHardwareDataType |
    awk -F': ' '/Model Name|Model Identifier|Chip|Total Number of Cores|Memory/ { print $1 ": " $2 }'
  shasum -a 256 scratch/gemma4.gturbo/manifest.json
  shasum -a 256 docs/benchmark-prompts/real-generation-v1/*.json
} 2>&1 | tee benchmark-results/system/system.txt
```

在分享系统文件之前请先审阅。过滤后的硬件命令省略了序列号和硬件 UUID。

如果你根据 `vm_stat` 计算内存，请使用其第一行打印的页面大小。不要假设为 4 KB；issue #80 中的 A18 Pro 报告使用了 16 KB 页面。

## 运行案例

对每个案例运行一次丢弃的预热：

```bash
for case_seed in \
  short-explanation:20260721 \
  medium-review:20260722 \
  long-synthesis:20260723; do
  case_id="${case_seed%%:*}"
  seed="${case_seed##*:}"
  .build/release/TurboFieldfareCLI \
    --model scratch/gemma4.gturbo \
    --messages-file "docs/benchmark-prompts/real-generation-v1/${case_id}.json" \
    --max-new 1024 \
    --max-context 4096 \
    --temperature 0.2 \
    --top-k 64 \
    --top-p 0.95 \
    --seed "$seed" \
    > "benchmark-results/warmup/${case_id}.stdout" \
    2> "benchmark-results/warmup/${case_id}.stderr"
done
```

然后在全新的进程中运行三个测量案例：

```bash
for case_seed in \
  short-explanation:20260721 \
  medium-review:20260722 \
  long-synthesis:20260723; do
  case_id="${case_seed%%:*}"
  seed="${case_seed##*:}"
  .build/release/TurboFieldfareCLI \
    --model scratch/gemma4.gturbo \
    --messages-file "docs/benchmark-prompts/real-generation-v1/${case_id}.json" \
    --max-new 1024 \
    --max-context 4096 \
    --temperature 0.2 \
    --top-k 64 \
    --top-p 0.95 \
    --seed "$seed" \
    > "benchmark-results/measured/${case_id}.stdout" \
    2> "benchmark-results/measured/${case_id}.stderr"
done

grep -h '^\[stop=' benchmark-results/measured/*.stderr |
  tee benchmark-results/summary.txt
```

每个测量结果的页脚必须显示 `stop=endOfTurn`。同时阅读三个输出文件：如果答案循环、重复某个块或结尾不完整，则拒绝该结果。报告每个页脚中的提示和生成 token 数量，因为不同的输出 token 会产生不同的路由负载。

## 报告结果

打开一个标题为 `Benchmark: <芯片>, <内存>, <macOS 版本>` 的 Issue，并包含：

- `benchmark-results/system/system.txt`；
- `benchmark-results/summary.txt`；
- 三个测量得到的 stdout 和 stderr 文件；
- 能源模式、Mac 是否连接电源，以及任何其他活动负载；以及
- 任何输出质量问题或协议变更。

仅当案例、提示 token、生成 token、设置和停止原因匹配时，才比较各行。[参考 M5 范围](BENCHMARKS.md#m5-测量解码) 使用受控的非重复续写进行逐 token 稳定测量，而此公开协议检查自主产品生成。

## 社区结果

以下测量结果由 GitHub 用户提交。此处收集仅供参考，并非受控硬件比较。提示长度、生成 token、存储、缓存状态和运行次数都会影响解码速度。

| 来源 | Mac | 内存 | 存储 | 提示 / 生成 token | 解码速度 | 测量方式 |
| --- | --- | ---: | --- | ---: | ---: | --- |
| [bangddong](https://github.com/bangddong) · [issue #80](https://github.com/drumih/turbo-fieldfare/issues/80) | A18 Pro MacBook Neo | 8 GB | 内置 SSD | 61 / 516 | 4.134 tok/s | 单次提交运行 |
| [bangddong](https://github.com/bangddong) · [issue #80](https://github.com/drumih/turbo-fieldfare/issues/80) | A18 Pro MacBook Neo | 8 GB | 内置 SSD | 430 / 780 | 3.672 tok/s | 单次提交运行 |
| [bangddong](https://github.com/bangddong) · [issue #80](https://github.com/drumih/turbo-fieldfare/issues/80) | A18 Pro MacBook Neo | 8 GB | 内置 SSD | 3,015 / 617 | 3.012 tok/s | 单次提交运行 |
| [Maxim Voronin](https://github.com/maxslamdunk) · [issue #116](https://github.com/drumih/turbo-fieldfare/issues/116) | M1 MacBook Air | 8 GB | 内置 256 GB SSD | 61 / 511 | 3.340 tok/s | 单次提交运行 |
| [Maxim Voronin](https://github.com/maxslamdunk) · [issue #116](https://github.com/drumih/turbo-fieldfare/issues/116) | M1 MacBook Air | 8 GB | 内置 256 GB SSD | 430 / 669 | 3.053 tok/s | 单次提交运行 |
| [Maxim Voronin](https://github.com/maxslamdunk) · [issue #116](https://github.com/drumih/turbo-fieldfare/issues/116) | M1 MacBook Air | 8 GB | 内置 256 GB SSD | 3,015 / 604 | 2.642 tok/s | 单次提交运行 |
| [German](https://github.com/iGerman00) · [issue #76](https://github.com/drumih/turbo-fieldfare/issues/76) | M1 MacBook Air | 16 GB | 内置 SSD | 61 / 511 | 7.802 tok/s | 单次提交运行 |
| [German](https://github.com/iGerman00) · [issue #76](https://github.com/drumih/turbo-fieldfare/issues/76) | M1 MacBook Air | 16 GB | 内置 SSD | 430 / 669 | 7.173 tok/s | 单次提交运行 |
| [German](https://github.com/iGerman00) · [issue #76](https://github.com/drumih/turbo-fieldfare/issues/76) | M1 MacBook Air | 16 GB | 内置 SSD | 3,015 / 604 | 6.093 tok/s | 单次提交运行 |
| [gandalfk7](https://github.com/gandalfk7) · [issue #94](https://github.com/drumih/turbo-fieldfare/issues/94) | M1 Mac mini | 16 GB | 内置 512 GB SSD | 61 / 511 | 6.754 tok/s | 单次提交运行 |
| [gandalfk7](https://github.com/gandalfk7) · [issue #94](https://github.com/drumih/turbo-fieldfare/issues/94) | M1 Mac mini | 16 GB | 内置 512 GB SSD | 430 / 669 | 6.265 tok/s | 单次提交运行 |
| [gandalfk7](https://github.com/gandalfk7) · [issue #94](https://github.com/drumih/turbo-fieldfare/issues/94) | M1 Mac mini | 16 GB | 内置 512 GB SSD | 3,015 / 604 | 5.570 tok/s | 单次提交运行 |
| [Felix Li](https://github.com/dt1dr) · [issue #37](https://github.com/drumih/turbo-fieldfare/issues/37) | M1 Pro MacBook Pro | 16 GB | 内置 SSD | 61 / 511 | 9.477 tok/s | 单次提交运行 |
| [Felix Li](https://github.com/dt1dr) · [issue #37](https://github.com/drumih/turbo-fieldfare/issues/37) | M1 Pro MacBook Pro | 16 GB | 内置 SSD | 430 / 669 | 8.576 tok/s | 单次提交运行 |
| [Felix Li](https://github.com/dt1dr) · [issue #37](https://github.com/drumih/turbo-fieldfare/issues/37) | M1 Pro MacBook Pro | 16 GB | 内置 SSD | 3,015 / 604 | 7.805 tok/s | 单次提交运行 |
| [Vaibhav Malik](https://github.com/VaibhavMalik4187) · [issue #64](https://github.com/drumih/turbo-fieldfare/issues/64) | M1 Max MacBook Pro | 64 GB | 内置 SSD | 61 / 511 | 22.888 tok/s | 单次提交运行 |
| [Vaibhav Malik](https://github.com/VaibhavMalik4187) · [issue #64](https://github.com/drumih/turbo-fieldfare/issues/64) | M1 Max MacBook Pro | 64 GB | 内置 SSD | 430 / 669 | 22.043 tok/s | 单次提交运行 |
| [Vaibhav Malik](https://github.com/VaibhavMalik4187) · [issue #64](https://github.com/drumih/turbo-fieldfare/issues/64) | M1 Max MacBook Pro | 64 GB | 内置 SSD | 3,015 / 604 | 20.493 tok/s | 单次提交运行 |
| [stefinuxha](https://github.com/stefinuxha) · [issue #131](https://github.com/drumih/turbo-fieldfare/issues/131) | M2 Mac mini | 16 GB | 未报告 | 61 / 511 | 9.674 tok/s | 单次提交运行 |
| [stefinuxha](https://github.com/stefinuxha) · [issue #131](https://github.com/drumih/turbo-fieldfare/issues/131) | M2 Mac mini | 16 GB | 未报告 | 430 / 669 | 8.889 tok/s | 单次提交运行 |
| [stefinuxha](https://github.com/stefinuxha) · [issue #131](https://github.com/drumih/turbo-fieldfare/issues/131) | M2 Mac mini | 16 GB | 未报告 | 3,015 / 604 | 6.578 tok/s | 单次提交运行 |
| [Matt 'Smartis' W](https://github.com/0xSmartis) · [issue #69](https://github.com/drumih/turbo-fieldfare/issues/69) | M2 Pro Mac mini | 16 GB | 内置 SSD | 61 / 511 | 15.713 tok/s | 单次提交运行 |
| [Matt 'Smartis' W](https://github.com/0xSmartis) · [issue #69](https://github.com/drumih/turbo-fieldfare/issues/69) | M2 Pro Mac mini | 16 GB | 内置 SSD | 430 / 669 | 17.826 tok/s | 单次提交运行 |
| [Matt 'Smartis' W](https://github.com/0xSmartis) · [issue #69](https://github.com/drumih/turbo-fieldfare/issues/69) | M2 Pro Mac mini | 16 GB | 内置 SSD | 3,015 / 604 | 15.755 tok/s | 单次提交运行 |
| [Eli Smith](https://github.com/eliliam) · [issue #139](https://github.com/drumih/turbo-fieldfare/issues/139) | M2 Pro MacBook Pro | 16 GB | 内置 SSD | 61 / 511 | 11.749 tok/s | 单次提交运行 |
| [Eli Smith](https://github.com/eliliam) · [issue #139](https://github.com/drumih/turbo-fieldfare/issues/139) | M2 Pro MacBook Pro | 16 GB | 内置 SSD | 430 / 669 | 10.428 tok/s | 单次提交运行 |
| [Eli Smith](https://github.com/eliliam) · [issue #139](https://github.com/drumih/turbo-fieldfare/issues/139) | M2 Pro MacBook Pro | 16 GB | 内置 SSD | 3,015 / 604 | 9.384 tok/s | 单次提交运行 |
| [elroyonline](https://github.com/elroyonline) · [issue #59](https://github.com/drumih/turbo-fieldfare/issues/59) | M2 Max Mac Studio | 32 GB | 外置 PCIe NVMe | 61 / 511 | 25.310 tok/s | 单次提交运行 |
| [elroyonline](https://github.com/elroyonline) · [issue #59](https://github.com/drumih/turbo-fieldfare/issues/59) | M2 Max Mac Studio | 32 GB | 外置 PCIe NVMe | 430 / 669 | 25.172 tok/s | 单次提交运行 |
| [elroyonline](https://github.com/elroyonline) · [issue #59](https://github.com/drumih/turbo-fieldfare/issues/59) | M2 Max Mac Studio | 32 GB | 外置 PCIe NVMe | 3,015 / 604 | 23.730 tok/s | 单次提交运行 |
| [Benjamin Schilling](https://github.com/benjamin-schilling) · [issue #27](https://github.com/drumih/turbo-fieldfare/issues/27) | M3 Pro MacBook Pro | 18 GB | 内置 SSD | 61 / 516 | 19.09 tok/s | 单次提交运行 |
| [Benjamin Schilling](https://github.com/benjamin-schilling) · [issue #27](https://github.com/drumih/turbo-fieldfare/issues/27) | M3 Pro MacBook Pro | 18 GB | 内置 SSD | 430 / 780 | 16.50 tok/s | 单次提交运行 |
| [Benjamin Schilling](https://github.com/benjamin-schilling) · [issue #27](https://github.com/drumih/turbo-fieldfare/issues/27) | M3 Pro MacBook Pro | 18 GB | 内置 SSD | 3,015 / 617 | 13.88 tok/s | 单次提交运行 |
| [gandalfk7](https://github.com/gandalfk7) · [issue #95](https://github.com/drumih/turbo-fieldfare/issues/95) | M4 Mac mini | 16 GB | 内置 256 GB SSD | 61 / 516 | 10.847 tok/s | 单次提交运行 |
| [gandalfk7](https://github.com/gandalfk7) · [issue #95](https://github.com/drumih/turbo-fieldfare/issues/95) | M4 Mac mini | 16 GB | 内置 256 GB SSD | 430 / 780 | 9.878 tok/s | 单次提交运行 |
| [gandalfk7](https://github.com/gandalfk7) · [issue #95](https://github.com/drumih/turbo-fieldfare/issues/95) | M4 Mac mini | 16 GB | 内置 256 GB SSD | 3,015 / 617 | 8.658 tok/s | 单次提交运行 |
| [22f](https://github.com/22f) · [issue #23](https://github.com/drumih/turbo-fieldfare/issues/23) | M4 Mac mini | 16 GB | 内置 256 GB SSD | 61 / 516 | 11.38 tok/s | 五次运行中位数 |
| [22f](https://github.com/22f) · [issue #23](https://github.com/drumih/turbo-fieldfare/issues/23) | M4 Mac mini | 16 GB | 内置 256 GB SSD | 430 / 780 | 8.43 tok/s | 五次运行中位数 |
| [22f](https://github.com/22f) ·