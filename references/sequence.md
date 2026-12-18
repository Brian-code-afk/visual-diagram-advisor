# SequenceDiagram 规范（Mermaid）

## 适用
3 个及以上参与者、模块或服务的时序交互、请求响应链。

## 标准骨架
sequenceDiagram
    participant C as 浏览器
    participant G as 网关
    participant S as 后端服务
    participant DB as 数据库

    C->>G: GET /api/user
    G->>G: 校验 Token / 限流
    alt 校验通过
        G->>S: 转发请求
        S->>DB: SELECT user
        DB-->>S: 用户记录
        S-->>G: 200 + JSON
        G-->>C: 200 + JSON
    else 校验失败
        G-->>C: 401 Unauthorized
    end

## 硬规则
- 参与者名称用短别名（participant C as 浏览器），不要全写长路径。
- 请求用实线 ->>，返回用虚线 -->>。
- 分支/异常用 alt / else / end；循环用 loop。
- 自调用用 G->>G: 动作，保持简洁。
- 不要给每条消息写长段说明；必要时只在关键步骤加一句。
- 参与方超过 6 个时，先考虑拆成两张图，避免横向过宽。