# LLM Agent Evaluation & Benchmarks

[TOC]



## Res
### Related Topics
↗ [Agentic LLMs & LLM Agent Harness](../LLM%20Training,%20Utilization,%20and%20Evaluation/LLM%20Utilization%20&%20Application%20&%20Harness%20Engineering/🫣%20Agentic%20LLMs%20&%20LLM%20Agent%20Harness/Agentic%20LLMs%20&%20LLM%20Agent%20Harness.md)
↗ [Cyber Evaluation & Benchmarks](Cyber%20Evaluation%20&%20Benchmarks.md)

↗ [AI4SE](../../../../../Software%20Engineering/🤖%20AI4SE/AI4SE.md)
↗ [AI4Code](../../../../../Software%20Engineering/🤖%20AI4SE/🤔%20AI4Code/AI4Code.md)

↗ [AI Powered Dev & Vibe Coding](../../../../../Software%20Engineering/🤖%20AI4SE/🦾%20AI%20Powered%20Dev%20&%20Vibe%20Coding/AI%20Powered%20Dev%20&%20Vibe%20Coding.md)
- ↗ [OpenAI Codex](../../../../../Software%20Engineering/🤖%20AI4SE/🦾%20AI%20Powered%20Dev%20&%20Vibe%20Coding/AI%20Coding%20Assistant%20&%20Agents/OpenAI%20Codex.md)
- ↗ [Claude Code](../../../../../Software%20Engineering/🤖%20AI4SE/🦾%20AI%20Powered%20Dev%20&%20Vibe%20Coding/AI%20Coding%20Assistant%20&%20Agents/Claude%20Code.md)
- ↗ [Pi](../../../../../Software%20Engineering/🤖%20AI4SE/🦾%20AI%20Powered%20Dev%20&%20Vibe%20Coding/AI%20Coding%20Assistant%20&%20Agents/Pi.md)
- ↗ [Kimi Code](../../../../../Software%20Engineering/🤖%20AI4SE/🦾%20AI%20Powered%20Dev%20&%20Vibe%20Coding/AI%20Coding%20Assistant%20&%20Agents/Kimi%20Code.md)
- ↗ [DeepSeek Harness (dsh) & Superagent](../../../../../Software%20Engineering/🤖%20AI4SE/🦾%20AI%20Powered%20Dev%20&%20Vibe%20Coding/AI%20Coding%20Assistant%20&%20Agents/DeepSeek%20Harness%20%28dsh%29%20&%20Superagent.md)
- ↗ [Tencent CodeBuddy](../../../../../Software%20Engineering/🤖%20AI4SE/🦾%20AI%20Powered%20Dev%20&%20Vibe%20Coding/AI%20Coding%20Assistant%20&%20Agents/Tencent%20CodeBuddy.md)

↗ [AI Agent Assistants & Personal Agents & LLM OS](../../../../../Software%20Engineering/🤖%20AI4SE/AI%20Agent%20Assistants%20&%20Personal%20Agents%20&%20LLM%20OS/AI%20Agent%20Assistants%20&%20Personal%20Agents%20&%20LLM%20OS.md)
- ↗ [OpenAI Dots](../../../../../Software%20Engineering/🤖%20AI4SE/AI%20Agent%20Assistants%20&%20Personal%20Agents%20&%20LLM%20OS/OpenAI%20Dots.md)
- ↗ [Claude Duet](../../../../../Software%20Engineering/🤖%20AI4SE/AI%20Agent%20Assistants%20&%20Personal%20Agents%20&%20LLM%20OS/Claude%20Duet.md)
- ↗ [openclaw](../../../../../Software%20Engineering/🤖%20AI4SE/AI%20Agent%20Assistants%20&%20Personal%20Agents%20&%20LLM%20OS/openclaw.md)
- ↗ [Hermes Agent](../../../../../Software%20Engineering/🤖%20AI4SE/AI%20Agent%20Assistants%20&%20Personal%20Agents%20&%20LLM%20OS/Hermes%20Agent.md)
- ↗ [Tencent WorkBuddy](../../../../../Software%20Engineering/🤖%20AI4SE/AI%20Agent%20Assistants%20&%20Personal%20Agents%20&%20LLM%20OS/Tencent%20WorkBuddy.md)


### Papers


### Other Resources
https://www.personalagenteval.com/leaderboard/



## Intro
### Popular Evaluation Framework (Workflow)
https://inspect.aisi.org.uk/
An open-source framework for large language model evaluations

https://github.com/modelscope/evalscope
**EvalScope** is an open-source framework from [ModelScope](https://modelscope.cn/) for model evaluation and load testing. It supports language and multimodal models, agents, embedding models, rerankers and image generators.

https://www.harborframework.com/
harbor: evaluate agents in sandboxed environments

https://aws.smith.langchain.com/
https://reference.langchain.com/python/langsmith
https://www.langchain.com/langsmith-platform
LangSmith is the framework-agnostic agent engineering platform.


https://github.com/coze-dev/coze-loop  
[Coze Loop](https://www.coze.cn/loop) is a developer-oriented, platform-level solution focused on the development and operation of AI agents. It addresses various challenges faced during the AI agent development process, providing full lifecycle management capabilities from development, debugging, evaluation, to monitoring.


### Popular Benchmark (Test Cases)
BFCL
$\tau^2$-bench
Calw-eval
SWE-bench
Terminal-Bench
WebArena
OSWorld
AppWorld
MCPMark
DeepResearch Bench



## LLM Agent Benchmark & Evaluation Design

Literatures:
- benchmark construction: what new ability to test?
- Diagnostic evaluation: why agent failed?
- Evaluation validation: whether the evaluation result is reliable
- Evaluation methodology: how to evaluate more reliably? (in a scientific way)


### What To Eval?


### How To Eval?
How to test + How to grade


#### Tool Chain
Model evaluation
- EvalScope
- OpenCompass
- lm-evaluation-harness
- olmo-eval

Agent evaluation & env
- Inspect AI
- $\tau$-bench
- AppWorld
- Meta ARe
- Qwen DeepPlanning

LLMOps & Agent observability
- LangSmith
- Langfuse
- MLflow
- Coze loop
- Braintrust

Data & statistic analysis 
- python
- sql
- pandas /polars
- DuckDB
- Spark
- SciPy

Infra
- etc.


### How To Eval the Eval?



## Ref
