# ChatHone

## 进度记录

### 2026 年 12 月 1 日 · 桌面接入、后训练与产品顾问试答

ChatHone 言炼是面向企业 IT 的对话式模型后训练平台。

- **工作台**已在测试环境跑通从上传资料、训练、登记部署到新模型试答的流程。知识库问答可以展开引用，回看原文。
- **桌面接入**已在 Windows 隔离联调中验证。客户端内嵌工作台能与浏览器读取同一条测试会话。macOS 已完成 Apple 芯片版本构建，安装和原生登录待验收。
- **产品顾问**完成了同一批开发题上的模型对照。基础模型的业务题通过率高于本轮监督微调和强化学习版本，当前演示继续使用基础模型。下一轮将补充资料冲突和适用条件的训练示例。
- **下一步**由企业 IT 验证独立部署和试答，再由业务人员核对原文、反馈错答，配合 IT 复测。

[完整报告（离线 HTML）](./2026-12-01-progress.html)。打开文件页后，可点右上角的 **Download raw file** 下载，用浏览器阅读。

## 公开 HTML 资料

共 61 篇。下载整个仓库后，打开 [可搜索的离线目录](./reports/index.html) 可按主题或关键词找文稿。只读一篇时，点下方标题，再在 GitHub 文件页选择 **Download raw file**。

同一稿件的重复附件共用一个入口，有实质改动的历史版本分别收录。工作台与审核页面使用虚构样例。研究导读附有原厂资料和论文链接。

### 进度与里程碑（11 篇）

- [从资料到模型试答](./2026-12-01-progress.html)
- [算力管理客户端与言炼的联调进度](./reports/desktop-and-workbench.html)
- [月度进展 · 从资料接入到模型试答](./reports/november-summary.html)
- [图解周报 · 如何读懂工作台与训练记录](./reports/weekly-illustrated.html)
- [阶段汇报 · 检索训练与工作台整合](./reports/retrieval-and-workbench-stage.html)
- [阶段汇报 · 从资料到自主检索问答](./reports/retrieval-training-stage.html)
- [工作台与训练验收里程碑](./reports/weekly-milestones.html)
- [检索、训练与界面如何汇合](./reports/weekly-integration-timeline.html)
- [开发周报 · 从功能整合到专项验收](./reports/weekly-development.html)
- [开发周报 · 工作台与模型交付的并行进展](./reports/weekly-engineering-streams.html)
- [项目周报 · 从上传资料到使用模型](./reports/weekly-user-journeys.html)

### 工程与架构（14 篇）

- [从资料到模型的后训练框架](./reports/framework-panorama.html)
- [从运行快照到目标架构](./reports/architecture-comparison.html)
- [资料、检索与训练的运行现状](./reports/architecture-current.html)
- [依赖就绪时的工作台架构](./reports/architecture-target.html)
- [一次任务在工作台内如何流转](./reports/runtime-flow.html)
- [多阶段训练如何决定是否继续](./reports/training-gates.html)
- [后训练框架 · 操作与场景交接](./reports/posttraining-handover.html)
- [架构与工作流图 · 浏览器显示核查](./reports/diagram-display-verification.html)
- [受控配方搜索的接入设计](./reports/recipe-search-design.html)
- [配方搜索方法与工程模块的对应关系](./reports/recipe-method-mapping.html)
- [配方搜索如何选出最终模型](./reports/recipe-search-method.html)
- [用户视角的后训练流水线](./reports/user-training-pipeline.html)
- [从一句训练需求到结果回读](./reports/training-dialogue-demo.html)
- [从需求到验收的能力评审](./reports/requirements-review.html)

### 评测与工作台示例（7 篇）

- [产品顾问 · 试答与出处](./reports/advisor-workspace.html)
- [评测审核页 · 批次复核版](./reports/review-benchmark.html)
- [资料管理工作台 · 从版本到模型试问](./reports/material-training-workspace.html)
- [评测审核页 · 试做版](./reports/review-pilot.html)
- [评测审核页 · 证据复核版](./reports/review-pilot-revised.html)
- [训练计划图 · 任务状态示例](./reports/task-plan-example.html)
- [工作台入口 · 浏览器与桌面端](./reports/workspace-entrypoints.html)

### 交流与场景（14 篇）

- [ChatHone 言炼通用技术方案](./reports/general-technical-design.html)
- [后训练工程进展与业务数据治理](./reports/governance-engineering-progress.html)
- [耐用消费品知识助手试点](./reports/industry-knowledge-pilot.html)
- [产品知识试点中的数据预处理与评测](./reports/data-preparation-pilot.html)
- [用企业资料回答员工的问题](./reports/enterprise-value.html)
- [企业私域模型定制框架](./reports/private-model-framework.html)
- [让数据治理进入模型实验](./reports/traceable-model-development.html)
- [业务数据准备与反馈设计](./reports/feedback-design.html)
- [从对话需求到场景试用](./reports/task-first-pilot.html)
- [从算力到模型的框架设计](./reports/resource-delivery-design.html)
- [业务模型的需求规划与后训练编排](./reports/resource-delivery-orchestration.html)
- [业务模型交付与可选专项服务](./reports/extended-delivery.html)
- [面向业务验收的模型交付](./reports/delivery-brief.html)
- [从后训练难点看业务数据治理](./reports/governance-discussion.html)

### 研究与导读（15 篇）

- [自动化后训练论文导读](./reports/automated-post-training-reader.html)
- [有限训练预算下的结构化配方搜索](./reports/structured-recipe-optimization.html)
- [从业务资料到可审核的训练数据](./reports/knowledge-to-training.html)
- [后训练平台交付什么](./reports/post-training-platform-study.html)
- [教育试点如何选择第一项任务](./reports/education-pilot-design.html)
- [调研参考 · 原厂技术资料](./reports/public-reference-guide.html)
- [沿一次训练读懂两套开源框架](./reports/post-training-framework-atlas.html)
- [开源框架与托管用量如何比较](./reports/open-framework-metering.html)
- [知识转换中的人工判断与证据链](./reports/knowledge-conversion-review.html)
- [教育资源共享中的岗位与协作](./reports/education-resource-workflows.html)
- [从实验到推理的产品链路](./reports/applied-compute-product.html)
- [一句话怎样变成模型任务](./reports/natural-language-training-agent.html)
- [教育资源服务的试点任务设计](./reports/education-resource-pilot-early.html)
- [强化学习即服务 · 训练循环与交付边界](./reports/managed-rl-overview.html)
- [强化学习即服务 · 从任务设计到选型](./reports/managed-rl-guide.html)
