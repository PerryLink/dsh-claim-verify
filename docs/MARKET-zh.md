# dsh-claim-verify（断言支撑核对）

面向 DeepSeek Harness 的纯本地、确定性断言核对插件：逐字节检查来源原文是否真正支撑论点，覆盖逐字片段、数字字面量、带标签数值、否定极性与限定强度，并输出 **REP v1** 与 **SARIF 2.1.0** 报告。

![dsh-claim-verify 工具卡片](assets/dsh-claim-verify-tool-card-2026-12-13.png)

## 适用场景

- **综述与引言防幻觉核查**：发现引文数字写错（如 `d = 0.80` 对比原文 `d = 0.45`）、否定句误改为肯定句、相关性结论被夸大为因果证明。
- **审稿与研究证据链**：与 `dsh-doc-anchor`、`dsh-cite-verify` 衔接，将断言核对结果绑定至 REP v1 证据并导出 SARIF 2.1.0 质检报告。

## 核心工具

- **`claim_check`**：执行五项确定性检查（逐字片段、数字字面量、带标签数值冲突、否定极性、限定/因果强度），无逐字依据的转述诚实标记为 `insufficient`。
- **`claim_bind`**：将核对结果绑定至 `doc_anchor` 或 `cite_verify` 已入库的 REP v1 证据记录。
- **`claim_report`**：导出结构化 Markdown 摘要表与 SARIF 2.1.0 报告。

## 工作流程

![dsh-claim-verify 确定性核验流程图](assets/dsh-claim-verify-flow-v5-light.svg)

## 安装与配置

```bash
dsh plugin --profile <name> add dsh-claim-verify
```

参数结构、归一化阈值与 REP 集成说明见 `docs/configuration.md`。

## 安全边界与兼容性

- **纯离线零 LLM**：零网络请求、零外部模型调用，所有结果均可由原文确定性复现。
- **严格边界**：仅检验断言与所附原文片段的一致性，不评价原始文献本身的科学有效性。
- **兼容环境**：DSH `>=0.4.0-rc.1 <0.5.0-0`（已适配 `0.4.1-alpha.1` PTC 默认模式）· Node `^24.22.3 || >=26.13.1` · Apache-2.0。
