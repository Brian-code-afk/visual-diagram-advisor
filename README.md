# visual-diagram-advisor

一个用于 AI Agent 的轻量级 Skill：解决大模型在解释技术内容时，默认用抽象纯文本/ASCII 画图、不知道该切换什么视觉格式的问题。

## 它解决什么

主流 AI 在画流程图、架构图、神经网络示意图时，经常直接输出纯文本字符画，可读性差；实际上模型有能力输出 Mermaid、SVG 等结构化图表，只是缺少“何时用哪种图”的显式决策规则。

本 Skill 不教模型领域知识，而是提供一层**视觉格式决策与输出约束**：

- 什么时候该画图，什么时候不该画图
- 根据内容关系（流程 / 时序 / 状态 / 拓扑 / 对比）映射到合适的图型或表格
- 分层渲染方案：Mermaid 快速可读档 + 零依赖 SVG 教材示意档 + 单文件 HTML 复杂排版档
- 输出介质感知（对话界面用 Mermaid/SVG/HTML，终端/邮件等给出可读降级）
- 禁止反模式（如用 ASCII 画复杂多节点图、把长命令塞进节点、用户说画图却只给表格）

## 设计原则

- **结构路由，而非学科枚举**：不按“深度学习/生物/金融”分文件，而按“流程/时序/状态/拓扑”等通用关系分，避免 references 无限膨胀。
- **渐进披露**：`SKILL.md` 保持精简，细节放 `references/`，按需加载。
- **零特殊渲染依赖优先**：Markdown 表格 → Mermaid → 内联 SVG/单文件 HTML → 纯文本降级，不要求用户装 Graphviz/TikZ/matplotlib。
- **干净交付**：不在回复中暴露自检清单、规则行号或内部渲染工具链。

## 目录结构

```text
visual-diagram-advisor/
├── SKILL.md
├── README.md
├── .gitignore
├── references/
│   ├── flowchart.md
│   ├── sequence.md
│   ├── state.md
│   ├── architecture.md
│   ├── html-single-file.md
│   └── anti-patterns.md
└── examples/
    ├── 三层隐藏层神经网络示意图.svg
    ├── 三层隐藏层神经网络示意图.html
    └── 三层隐藏层神经网络示意图.png
```

## 已实测能力

- 神经网络/拓扑结构 → Mermaid 层聚合快速档 + SVG 教材示意档（圆形节点、层框、示意连线）
- 状态生命周期 → `stateDiagram-v2`
- 多参与者交互 → `sequenceDiagram`（含 `alt` 分支）
- 带分支/回边流程 → `flowchart TB`
- 高密度技术对比 → 极简结构图 + Markdown 表格 + 代码块
- 邮件/纯文本场景 → 编号列表/纯文本表为主，Mermaid 源码仅备用
- 复杂排版/可分享技术速览页 → 单文件 HTML（内联 SVG + 表格 + 代码卡，离线可用）
- 跨学科泛化 → 生物流程、历史因果链/时间线、法律状态机、文学属性对比均路由正确

## 使用方式

将本目录放入你的 Agent Skills 目录（或对应平台支持的 skill 加载路径），在对话中提出画图/示意图/架构图需求即可触发。

## 状态

v0.4：核心 `SKILL.md` 与 6 个 `references/` 规范已补齐；完成 IT 与跨学科回归测试，新增单文件 HTML 输出档；`examples/` 收录神经网络教材档示例，供风格仿写。