# 开源 AI 与开发工具合集

本仓库用于学习和实验。原作者的代码及许可证保留，不代表这些项目由本仓库作者开发。

## 已直接存入仓库的源代码

- [AI Travel Agent](projects/ai-travel-agent/)：已导入的云端/本地 AI 旅行规划示例。
- 本次新增 **21 个项目目录、109 个原始文件**（包含 Python 代码、文档、依赖清单及上游测试文件）。
- 所有新增原始文件均使用 Git blob SHA 与上游固定版本逐个比对，完全一致。

| 功能 | 源代码目录 | 文件数 |
|---|---|---:|
| AI 数据分析（CSV / Excel） | [ai_data_analysis_agent](projects/awesome-llm-apps/starter_ai_agents/ai_data_analysis_agent) | 3 |
| OpenAI AI 研究助手 | [openai_research_agent](projects/awesome-llm-apps/starter_ai_agents/openai_research_agent) | 3 |
| 博客转播客 | [ai_blog_to_podcast_agent](projects/awesome-llm-apps/starter_ai_agents/ai_blog_to_podcast_agent) | 3 |
| GitHub MCP 助手 | [github_mcp_agent](projects/awesome-llm-apps/mcp_ai_agents/github_mcp_agent) | 3 |
| 本地 RAG 知识库 | [local_rag_agent](projects/awesome-llm-apps/rag_tutorials/local_rag_agent) | 3 |
| 依赖清单检查技能 | [dependency-doctor](projects/awesome-llm-apps/agent_skills/dependency-doctor) | 4 |
| Git 提交历史分析技能 | [commit-archaeologist](projects/awesome-llm-apps/agent_skills/commit-archaeologist) | 4 |
| 依赖版本与发布跟踪 | [release_radar_agent](projects/awesome-llm-apps/always_on_agents/release_radar_agent) | 13 |
| OpenAI Agents SDK 入门 | [1_starter_agent](projects/awesome-llm-apps/ai_agent_framework_crash_course/openai_sdk_crash_course/1_starter_agent) | 8 |
| 多智能体教学助手 | [ai_teaching_agent_team](projects/awesome-llm-apps/advanced_ai_agents/multi_agent_apps/agent_teams/ai_teaching_agent_team) | 3 |
| 依赖升级顾问（MCP） | [dependency_upgrade_advisor](projects/awesome-llm-apps/mcp_ai_agents/dependency_upgrade_advisor) | 3 |
| 模型 Token 优化 | [toonify_token_optimization](projects/awesome-llm-apps/advanced_llm_apps/llm_optimization_tools/toonify_token_optimization) | 6 |
| 多模型协作 | [mixture_of_agents](projects/awesome-llm-apps/starter_ai_agents/mixture_of_agents) | 3 |
| PDF 文档问答 | [chat_with_pdf](projects/awesome-llm-apps/advanced_llm_apps/chat_with_X_tutorials/chat_with_pdf) | 7 |
| GitHub 仓库问答 | [chat_with_github](projects/awesome-llm-apps/advanced_llm_apps/chat_with_X_tutorials/chat_with_github) | 4 |
| 基础 RAG | [rag_chain](projects/awesome-llm-apps/rag_tutorials/rag_chain) | 3 |
| 会议资料研究助手 | [ai_meeting_agent](projects/awesome-llm-apps/advanced_ai_agents/single_agent_apps/ai_meeting_agent) | 4 |
| 远程 MCP 工具桥接 | [openai_remote_mcp_bridge](projects/awesome-llm-apps/mcp_ai_agents/openai_remote_mcp_bridge) | 5 |
| OpenAI Agents SDK 工具调用教程 | [3_tool_using_agent](projects/awesome-llm-apps/ai_agent_framework_crash_course/openai_sdk_crash_course/3_tool_using_agent) | 18 |
| 多模型代码评审 | [llm_panel_agent_team](projects/awesome-llm-apps/advanced_ai_agents/multi_agent_apps/agent_teams/llm_panel_agent_team) | 5 |
| 代码变更范围分析技能 | [scope-creep-detector](projects/awesome-llm-apps/agent_skills/scope-creep-detector) | 4 |

共同来源：[Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/6930837675b2f0c6ab6a8f119e039d95025a1332)，Apache-2.0；[许可证](LICENSE-APACHE-2.0.txt)。上游相对链接有时依赖完整仓库，详见下方子模块。文件级来源和校验值见 [manifest.json](manifest.json)。

## 完整上游仓库与开发工具

以下大型开源仓库使用 Git submodule 保存固定版本的引用，而非将全部历史和文件重复提交到本仓库。原始仓库及其许可证、版权声明保留。使用 Git 初始化后可获取对应的完整源码。

| 类别 | 原始项目（固定版本） | 上游许可证 | 本地子模块路径 |
|---|---|---|---|
| AI 综合示例 | [Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/6930837675b2f0c6ab6a8f119e039d95025a1332) | Apache-2.0 | `upstream/awesome-llm-apps` |
| AI Agent | [openai/openai-agents-python](https://github.com/openai/openai-agents-python/tree/510ae4b53f909252fab2146777f361dc14f831b2) | MIT | `upstream/openai--openai-agents-python` |
| MCP | [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk/tree/61524795482ada3fbed90ddb4a778d0b6e277d24) | MIT | `upstream/modelcontextprotocol--python-sdk` |
| MCP | [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/27190e142ff46b7795382ebdb54bff916d751726) | Apache-2.0 / MIT / CC-BY-4.0 (transition; see LICENSE) | `upstream/modelcontextprotocol--servers` |
| MCP | [PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp/tree/bf2308919e54dd01584e7a011d54431bd323dea7) | Apache-2.0 | `upstream/PrefectHQ--fastmcp` |
| 自动化 | [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect/tree/e70f2bdb0582e263b51a18cf38f2d11def74e329) | Apache-2.0 | `upstream/PrefectHQ--prefect` |
| Web 开发 | [pallets/flask](https://github.com/pallets/flask/tree/49943b5a94413a530761350f04e896f76e8d620e) | BSD-3-Clause | `upstream/pallets--flask` |
| Python 自动化 | [psf/requests](https://github.com/psf/requests/tree/76dfda3dbbe33933fa68700320ad889a3b97aa6a) | Apache-2.0 | `upstream/psf--requests` |
| 数据应用 | [streamlit/streamlit](https://github.com/streamlit/streamlit/tree/8a24ff61e38e0a126deff52cd4bbea64a969a8a0) | Apache-2.0 | `upstream/streamlit--streamlit` |
| RAG / Agent | [langchain-ai/langchain](https://github.com/langchain-ai/langchain/tree/b2b14f505549c08bef5f5ea5bf08cdf15acbec5b) | MIT | `upstream/langchain-ai--langchain` |
| 向量数据库 | [qdrant/qdrant](https://github.com/qdrant/qdrant/tree/f3b7a4fba9f7876d436d11018c106e1f2f14e926) | Apache-2.0 | `upstream/qdrant--qdrant` |
| 多智能体 | [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph/tree/4748a0f968a89d49985f1a5fdada93897e687afe) | MIT | `upstream/langchain-ai--langgraph` |
| 数据分析 | [pandas-dev/pandas](https://github.com/pandas-dev/pandas/tree/d3a35f9b0d127a4c0c7e8148fd0430c90f8977a8) | BSD-3-Clause | `upstream/pandas-dev--pandas` |
| 编程工具 | [astral-sh/ruff](https://github.com/astral-sh/ruff/tree/dde529a40d4e6929705148af1ec3aed8292eae76) | MIT | `upstream/astral-sh--ruff` |
| 编程测试 | [pytest-dev/pytest](https://github.com/pytest-dev/pytest/tree/8b0f186316f578f82ccc844a5202e94817b1a5ae) | MIT | `upstream/pytest-dev--pytest` |
| AI 模型 | [huggingface/transformers](https://github.com/huggingface/transformers/tree/60758eb3a90f2aa18a911a4d56be0bb76e18f1d1) | Apache-2.0 | `upstream/huggingface--transformers` |
| Web API | [fastapi/fastapi](https://github.com/fastapi/fastapi/tree/be154114d8e42cb8700f6da5e674581ee45acca0) | MIT | `upstream/fastapi--fastapi` |
| 可视化工作流 | [langflow-ai/langflow](https://github.com/langflow-ai/langflow/tree/28adacade959d86f06041b86154a5cdefc86b3f1) | MIT | `upstream/langflow-ai--langflow` |

## 下载

仅下载本仓库中已经直接复制的文件：

```bash
git clone https://github.com/uii251/uiiiiii.git
cd uiiiiii
```

需要某一个大型项目时，按需初始化相应子模块，例如：

```bash
git submodule update --init --depth 1 upstream/awesome-llm-apps
git submodule update --init --depth 1 upstream/PrefectHQ--fastmcp
```

也可以一次获取全部子模块（数据量大，建议有足够磁盘空间与网络带宽；若浅克隆不支持对应固定提交，去掉 `--depth 1`）：

```bash
git submodule update --init --recursive --depth 1
```

GitHub 的普通 Download ZIP 不会自动包含子模块内容。

## 使用注意

- 这些是第三方源码，不是已经安装到 ChatGPT 的插件。
- 每个项目有自己的 README、Python 版本、依赖和 API 密钥要求。不要一次执行所有入口或安装全部依赖。
- 本次做了来源、许可证元数据、文件 SHA 以及明显硬编码密钥的基础检查；没有运行第三方代码、安装依赖或执行完整安全审计。
- 部分 Agent 可以访问外部服务、文件或 GitHub；运行前请检查权限、隐私和 API 成本，并使用隔离环境。
- 不要将 API key、访问令牌、个人文件、日志或其他秘密提交到 GitHub。
