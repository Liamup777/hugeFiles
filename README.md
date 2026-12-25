# hugeFiles

收录 vLLM 推理实验报告、算子实现文档和运行日志。按主题选择报告，按场景和日期查找日志。

## 实验报告与实现文档

| 主题 | 内容 | 文件 |
| --- | --- | --- |
| [A5 · W8A8 MoE 算子选型](vllm-reports/a5-w8a8-moe/) | 对比 GMM1、反量化、SwiGLU 与动态量化的融合和拼接。涵盖 500 组形状、逐核流水与投影宽度 H 的影响。 | [PDF](vllm-reports/a5-w8a8-moe/a5-moe-selection.pdf) · [交互 HTML](vllm-reports/a5-w8a8-moe/a5-moe-selection.html) |
| [A5 · MoE TopK 与 EPLB](vllm-reports/moe-eplb/) | TopK 与专家负载均衡映射融合的整网性能测试。 | [PDF](vllm-reports/moe-eplb/MoE-EPLB-serving-report.pdf) · [HTML](vllm-reports/moe-eplb/MoE-EPLB-serving-report.html) · [Word](vllm-reports/moe-eplb/MoE-EPLB-serving-report.docx) |
| [DeepSeek-V4.1-Flash · HiF4](vllm-reports/deepseek-v4.1-flash-hif4/) | MoE 与 Indexer 的 HiF4 仿真实现。 | [Word](vllm-reports/deepseek-v4.1-flash-hif4/DeepSeek-V4.1-Flash_MoE与Indexer的HiF4仿真实现.docx) |

**阅读 A5 选型报告**　先看第 1 页的选型表。第 2 至 6 页解释 16 × 32 和 4 × 128 为什么选型相反。第 7、8 页对比窄投影和宽投影。第 9 页列出 AIC 和 AIV 的实测数据。

在 GitHub 上可以直接预览 PDF。要使用交互版，请下载 HTML 后在浏览器中打开。A5 选型报告末尾可按模型、EP、本卡行数、活跃专家数和投影宽度筛选。

## 运行日志

| 场景 | 日期 | 文件 |
| --- | --- | --- |
| [PD 混合部署](vllm-logs/pd-mixed/) | [2026-12-17](vllm-logs/pd-mixed/2026-12-17/) | [任务输出](vllm-logs/pd-mixed/2026-12-17/task_d9a0009d-681c-40a2-a0f6-d241de537da0_a2cdcfaf-9e76-483e-9aae-a4a80a2cb818_output.txt) |

## 目录约定

- [vllm-reports](vllm-reports/) 下按主题建目录，同一报告的 PDF、HTML 和 Word 放在一起。
- [vllm-logs](vllm-logs/) 下按场景和日期建目录，保留任务输出的原始文件名。

原先在根目录的 A5 报告和 HiF4 文档已迁入上表对应目录。EPLB 报告和运行日志的路径保持不变。
