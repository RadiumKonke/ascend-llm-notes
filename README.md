# Ascend LLM Notes

昇腾（Ascend）平台大模型部署与推理性能验证笔记。

## 目标

- 在昇腾环境使用 vLLM-Ascend 部署 Qwen2.5 系列模型
- 验证 OpenAI 兼容接口调用链路
- 测试不同并发下的吞吐、时延与显存占用
- 探索 Agent 工作流在昇腾平台的适配

## 环境信息

| 项目 | 版本 |
|---|---|
| 算力 | Ascend 950 |
| CANN | 待记录 |
| PyTorch | 待记录 |
| vLLM | 待记录 |

## 部署步骤

1. 拉取 vLLM-Ascend 官方镜像
2. 启动容器并挂载模型目录
3. 拉起 OpenAI 兼容推理服务

```bash
python -m vllm.entrypoints.openai.api_server \
  --model /models/Qwen2.5-7B-Instruct \
  --device npu \
  --max-model-len 4096
