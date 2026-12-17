# visual-diagram-advisor

一个用于 AI Agent 的轻量级 Skill：解决大模型在解释技术内容时，默认用抽象纯文本/ASCII 画图、不知道该切换什么视觉格式的问题。

## 它解决什么

主流 AI 在画流程图、架构图、神经网络示意图时，经常直接输出纯文本字符画，可读性差；实际上模型有能力输出 Mermaid 等结构化图表，只是缺少“何时用哪种图”的显式决策规则。

本 Skill 不教模型领域知识，而是提供一层**视觉格式决策与输出约束**：

- 什么时候该画图，什么时候不该画图
- 根据内容关系（流程 / 时序 / 状态 / 拓扑 / 对比）映射到合适的图型或表格
- 输出介质感知（对话界面用 Mermaid，终端/邮件等给出可读降级）
- 禁止反模式（如用 ASCII 画复杂多节点图、把长命令塞进节点）

## 设计原则

- **结构路由，而非学科枚举**：不按“深度学习/生物/金融”分文件，而按“流程/时序/状态/拓扑”等通用关系分，避免 references 无限膨胀。
- **渐进披露**：`SKILL.md` 保持精简，细节放 `references/`，按需加载。
- **先跑通再扩展**：v0.1 只保留核心决策规则，不引入脚本、MCP 或重型模板。

## 目录结构（规划）

```text
visual-diagram-advisor/
├── SKILL.md
├── README.md
├── .gitignore
└── references/
    ├── flowchart.md
    ├── sequence.md
    ├── state.md
    ├── architecture.md
    └── anti-patterns.md