---
license: apache-2.0
tags: [agent, tool-calling, long-context, code-generation, hallucination-resistant, lora]
language:
- zh
- en
---

# FUA-OPEN-1.1

FUA Studio × EXPLORE AI 共同训练产出。

面向 Agent 编排、结构化工具调用与长上下文代码任务。

## 能力

- **结构化调用**：训练数据中严格 schema 函数调用样本以 3 倍权重注入，采用标准 `tool_calls` / `tool_call_id` 配对结构。
- **抗幻觉**：训练样本强制"有依据才回答"，结论须附可核查来源，或给出明确的不确定与拒答表述；不满足该约束的样本在质检阶段淘汰。
- **超长代码**：覆盖 8500+ 行单文件生成，训练样本取自真实仓库长文件并改造为连续续写任务。
- **Agent 长任务**：训练数据包含真实 GUI 交互、软件工程长任务与环境交互轨迹，含失败分析与恢复段。
- **Token 消耗**：推理链压缩配方，回答长度设硬上限约束，目标 token 消耗下降约 35%。
- **通用能力**：通用指令样本维持通用任务表现。

## 训练配置

LoRA（bf16，attention + router，冻结专家层），1 epoch，80,000 条严格质检样本，
上下文 32k，精度 bf16。

## 使用

发布渠道提供完整自包含权重，可直接加载：

```bash
vllm serve <模型目录>
```

或

```python
from swift import SwiftModel
model = SwiftModel.from_pretrained(model_id_or_path="<模型目录或仓库>")
```

## 支持方

- HYGON 海光
- 国家超级计算昆山中心
- 中国算力 C2NET
- 鹏城实验室

## 致谢

FUA Studio × EXPLORE AI 联合训练与工程支持。
