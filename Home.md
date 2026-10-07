> Cline 最核心的差异化，是在 GPT‑4 时代通过精心设计的 Prompt 和工具调用，把 AI 辅助编程体验从“补全代码”提升到“执行任务”。

> 但 2026 年的 Claude Sonnet 4、GPT‑5，模型本身的工具调用能力已经足够强悍。过去靠 Prompt 工程解决的问题，现在模型自己就能处理得很好。当模型足够聪明，精妙的 Prompt 设计的竞争壁垒就消失了。

# Agent Type
LLM agent
- utilize Large Language Models (LLMs) as their core engine to understand natural language, reason, plan, generate responses
- It can dynamically decide how to proceed or which tools to use

Workflow agent
- control the execution flow of other agents in predefined, deterministic patterns without using an LLM for the flow control itself
- **Predictable execution (Deterministic)**: perfect for structured processes, orchestration


# Drawback
Agent sprawl: Siloed deployments
- tool overload: 使用了太多不同的软件工具, 工具之间不整合、不兼容。这里的tool，不是指Agent tool，而是Agent本身
- Solution: A2A protocol

 