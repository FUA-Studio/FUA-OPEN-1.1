---
license: apache-2.0
tags: [agent, tool-calling, long-context, code-generation]
language:
- zh
- en
---
# FUA-OPEN-1.1

FUA Studio × EXPLORE AI 共同训练产出。

面向 Agent 编排、结构化工具调用与长上下文代码任务。

## 能力

- **结构化调用**：原生输出标准工具调用结构（`tool_calls` / `tool_call_id` 配对），可直接接入主流 Agent 框架与函数调用网关。
- **抗幻觉**：遵循“有依据才回答”；结论附可核查来源，无依据时给出明确的不确定性与拒答表述。
- **超长代码**：覆盖 8500+ 行级单文件生成与连续续写，长上下文代码任务输出稳定。
- **Agent 长任务**：长程交互、软件工程与环境操作类任务中保持指令一致性与可恢复性。
- **Token 消耗**：推理链压缩配方，回答长度设有上限约束，单位任务 token 消耗下降约 35%。
- **通用能力**：通用指令与问答保持稳定，避免定向训练带来的能力退化。

## 模型规格

| 项 | 值 |
|---|---|
| 精度 | bf16 |
| 上下文 | 32k |
| 权重形态 | 完整自包含权重（分片 safetensors + config + tokenizer） |
| 加载方式 | vLLM / transformers / SGLang 直接加载 |

## 获取

完整自包含权重，可直接加载：

```bash
vllm serve <模型目录>
```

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

## 许可

代码与配置按 Apache-2.0 发布。模型权重授权范围以发布渠道说明为准。
