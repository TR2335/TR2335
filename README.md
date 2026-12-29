<div align="center">

<img width="100%" src="./assets/hero-neon-v4.svg" alt="TR2335 neon skyline — Building useful AI in the neon city" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=2600&pause=900&color=FF6B97&center=true&vCenter=true&width=760&lines=AI+Application+Developer;RAG+%2F+AI+Agent+%2F+Local+LLMs;Turning+ideas+into+useful+tools" alt="AI Application Developer" />

<p>
  <a href="https://github.com/TR2335?tab=followers"><img src="https://img.shields.io/github/followers/TR2335?label=Followers&style=flat-square&logo=github&color=FF6B97&labelColor=0B1030" alt="Followers" /></a>
  <img src="https://komarev.com/ghpvc/?username=TR2335&label=Profile%20Views&color=38E1E8&style=flat-square" alt="Profile views" />
</p>

</div>

<img width="100%" src="./assets/divider-v2.svg" alt="Neon data stream divider" />

<img width="100%" src="./assets/whoami-panel.svg" alt="WHOAMI — AI 应用开发者，专注医疗 AI、RAG、AI Agent 与本地大模型；当前在做医疗 AI 随访、可治理 RAG 与 Agent 工作流" />

<img width="100%" src="./assets/divider-v2.svg" alt="Neon data stream divider" />

<img width="100%" src="./assets/gigs-medical.svg" alt="GIGS 医疗智能项目：MindBridge、MedBridge-Live-CN、CareBridge-Live、MedicalAgent、CDSS_RAG、chinese-medical-ner（均为私有项目）" />

<img width="100%" src="./assets/gigs-rag-lab.svg" alt="RAG 与智能体及实验项目：chuank、KGGraphRAG、BossHunter、local-deep-research、ML MedIntel" />

<div align="center">

🌐 **公开项目入口**　[chuank](https://github.com/TR2335/chuank)　·　[BossHunter](https://github.com/TR2335/BossHunter)　·　[local-deep-research](https://github.com/TR2335/local-deep-research)

</div>

<details>
<summary>📄 项目文字版（含完整简介与技术标签，私有项目不提供链接）</summary>

#### 🏥 MEDICAL AI · 医疗智能

- 🔒 **MindBridge · 心灵桥梁**（协作者参与 · Private）— 人机协同心理健康辅助平台。面向来访者、疏导师与管理员，集心理自评、情绪记录、AI 多轮疏导、人工预约与危机预警于一体；以向量检索支撑对话上下文，探索大模型、人工服务与安全边界如何协同，提供更连续、更可追溯的陪伴体验。`Spring Boot` · `Vue` · `Hybrid RAG` · `Vector Search`
- 🔒 **MedBridge-Live-CN · 医桥智联**（Private）— 出院后慢病随访临床 AI 平台。围绕心衰与 2 型糖尿病等慢病场景，整合居家健康数据、随访工作流与双时态药历图谱；探索中文语音多模态、院内大模型与隐私保护，让随访走向持续、主动的健康管理。`TypeScript` · `Multimodal AI` · `FHIR` · `Privacy`
- 🔒 **CareBridge-Live**（Private）— 居家住院与出院后护理转衔助手。整合全双工语音/视觉交互、FHIR 护士收件箱与长期随访路径，探索住院、居家与随访之间的连续护理协同，以结构化数据与工作流编排减轻护理团队的沟通与跟进负担。`FastAPI` · `Next.js` · `FHIR R4` · `Temporal`
- 🔒 **MedicalAgent**（Private）— 临床决策辅助 Agent。面向医生，围绕指南检索、鉴别诊断与风险评估组织多步推理与工具调用；基于 A2A 与 MCP 探索智能体在临床场景中的协作，强调证据来源、过程可追溯与医生最终决策的主导地位。`Python` · `A2A` · `MCP` · `FastAPI`
- 🔒 **CDSS_RAG**（Private）— 临床决策支持 RAG。可追溯 RAG 问答系统，以稠密、稀疏与 BM25 混合检索召回医疗知识，并通过重排提升证据相关性；叠加输入拦截、Claim 级事实核查与输出校验，探索让医疗回答有据可查、风险可控。`Python` · `RAG` · `Milvus` · `BGE`
- 🔒 **chinese-medical-ner**（协作者参与 · Private）— 中文医疗实体识别与本地资料问答系统，结合 MacBERT 完成医疗实体抽取，并以混合检索连接本地知识库；探索医疗 NLP 与私有化部署，让专业文本既能被结构化理解，也能被快速检索与问答复用。`MacBERT` · `FastAPI` · `Gradio` · `BGE`

#### 🔎 RAG & AGENTS · 检索与智能体

- 🌐 **[chuank](https://github.com/TR2335/chuank)**（Public）— RAG 检索服务。可独立运行的轻量 RAG 检索服务，覆盖多格式文档解析、切块、混合检索、重排与带引用的结果输出；内置拒答、忠实度评测、安全护栏与模型网关，探索检索系统从演示原型走向可治理服务的完整路径。`Python` · `RAG` · `BM25` · `FAISS`
- 🔒 **KGGraphRAG**（Private）— 知识图谱增强检索。安全优先的中医知识图谱与 Agentic GraphRAG 问答系统，将多源医用数据经解析、对齐与安全门禁入库为可追溯图谱；以三路混合检索、证据引用与确定性安全防火墙为核心，探索高风险问答的可信落地。`Neo4j` · `LangGraph` · `FastAPI` · `GraphRAG`
- ⭐ **[BossHunter](https://github.com/TR2335/BossHunter)**（开源参与 · Public）— 智能求职 Agent。围绕岗位信息处理、任务拆解与自动化执行构建工作流，为理解 Agent 如何连接真实业务、处理多步任务与异常提供实践样本，也启发自动化工具方向的持续探索。`AI Agent` · `Automation` · `Workflow`
- ⭐ **[local-deep-research](https://github.com/TR2335/local-deep-research)**（开源参与 · Public）— 本地大模型深度研究。结合多源信息检索与本地模型完成资料收集、分析与报告生成；强调隐私友好的研究流程，探索数据不出本地时，如何获得接近云端深度研究的使用体验。`Local LLMs` · `Deep Research` · `Privacy`

#### 🧪 LAB · 实验与实践

- 🔒 **ML · MedIntel**（Private）— 医疗智能决策与质量中枢。面向住院患者构建 24 小时临床恶化与 30 天再入院双目标风险模型，并提供事件触发评分与风险工作台；强调 fail-closed 服务、审计记录、模型解释与漂移监控，探索机器学习在临床安全约束下的工程化落地。`Python` · `FastAPI` · `scikit-learn` · `PostgreSQL`

</details>

<img width="100%" src="./assets/divider-v2.svg" alt="Neon data stream divider" />

<img width="100%" src="./assets/cyberware-panel.svg" alt="CYBERWARE 技能义体：RAG / GraphRAG、AI Agent、Python 后端、Local LLMs、Medical AI 及完整技术栈" />

<div align="center">

<img src="https://skillicons.dev/icons?i=py,java,ts,js,vue,spring,mysql,docker,git,github,vscode,linux&theme=dark" alt="Python, Java, TypeScript, JavaScript, Vue, Spring, MySQL, Docker, Git, GitHub, VS Code, Linux" />

</div>

<img width="100%" src="./assets/divider-v2.svg" alt="Neon data stream divider" />

<img width="100%" src="./assets/achievements-v2.svg" alt="成就与开源：BossHunter 累计提交 102 个 PR，其中 83 个已合并" />

> 🌐 持续参与开源项目 [BossHunter](https://github.com/shengjidaguai-china/BossHunter) 的开发与维护，累计提交 **102 个 PR**，其中 **83 个已合并**（截至 2026 年 12 月），涵盖功能开发、Bug 修复与体验优化。

<img width="100%" src="./assets/divider-v2.svg" alt="Neon data stream divider" />

<img width="100%" src="./assets/section-log.svg" alt="NIGHT CITY LOG · 夜城信号" />

<div align="center">

<sub>连续贡献 · Contribution streak</sub>

<img src="https://streak-stats.demolab.com?user=TR2335&theme=tokyonight&hide_border=true&background=070B1E&ring=FF6B97&fire=38E1E8&currStreakLabel=FF6B97&sideLabels=A7B0D6&dates=7E8AC0" alt="GitHub contribution streak" />

<br/>
<br/>

<sub>贡献活动 · Contribution activity</sub>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=TR2335&theme=tokyo-night&hide_border=true&area=true&bg_color=070B1E&color=E8ECFF&line=FF6B97&point=38E1E8" alt="GitHub contribution activity graph" />

<br/>
<br/>

<sub>贡献贪吃蛇 · Contribution snake</sub>

<img src="https://raw.githubusercontent.com/TR2335/TR2335/output/github-contribution-grid-snake-dark.svg" alt="GitHub contribution snake" />

</div>

<img width="100%" src="./assets/divider-v2.svg" alt="Neon data stream divider" />

<div align="center">

🌃 **Build useful AI in the neon city.**

<sub>— TR2335 · 信号不断，继续构建 · 欢迎交流与合作 —</sub>

</div>

<img width="100%" src="./assets/footer-neon-v2.svg" alt="Thanks for visiting — see you in the neon city" />
