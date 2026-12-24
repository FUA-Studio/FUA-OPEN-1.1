# FUA-OPEN-1.1

FUA Studio × EXPLORE AI 共同训练产出。

面向 Agent 编排、结构化工具调用与长上下文代码任务。

## 能力

| 能力 | 指标 |
|---|---|
| 结构化调用 | 训练数据中严格 schema 函数调用样本以 3 倍权重注入，工具调用采用标准 `tool_calls` / `tool_call_id` 配对结构 |
| 抗幻觉 | 训练样本强制"有依据才回答"：结论须附可核查来源，或给出明确的不确定与拒答表述；不满足该约束的样本在质检阶段淘汰 |
| 超长代码 | 覆盖 8500+ 行单文件生成能力，训练样本取自真实仓库长文件并改造为连续续写任务 |
| Agent 长任务 | 训练数据包含真实 GUI 交互、软件工程长任务与环境交互轨迹，含失败分析与恢复段 |
| Token 消耗 | 推理链压缩配方，回答长度设硬上限约束，目标 token 消耗下降约 35% |
| 通用能力 | 通用指令样本维持通用任务表现，防止定向训练导致的遗忘 |

## 模型规格

| 项 | 值 |
|---|---|
| 架构 | MoE 稀疏激活 |
| 精度 | bf16 |
| 上下文 | 32k |
| 训练方式 | LoRA（attention + router，冻结专家层） |
| 训练轮次 | 1 epoch |
| 训练数据 | 80,000 条，六道质量关卡：结构完整性、格式合法性、来源可信度、重复度、乱码比例、长度窗口 |

## 获取

完整自包含权重，可直接以 vLLM / transformers / SGLang 加载。

```bash
vllm serve <模型目录>
```

```python
from swift import SwiftModel
model = SwiftModel.from_pretrained(model_id_or_path="<模型目录或仓库>")
```

完整自包含权重（safetensors 分片 + config + tokenizer）与校验信息见本仓库 Releases v1.0.0 资产；ModelScope 同名仓库同步发布。

## 支持方

- HYGON 海光
- 国家超级计算昆山中心
- 中国算力 C2NET
- 鹏城实验室

## 致谢

FUA Studio × EXPLORE AI 联合训练与工程支持。

## 许可

代码与配置按 Apache-2.0 发布。模型权重授权范围以发布渠道说明为准。
