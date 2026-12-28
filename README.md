# 金融审计 AI 工作台

一个面向金融审计教学与实务演练的**单文件本地 AI 工作台**，包含：

- 提示词工程训练（六要素模板、DeepSeek AI 评分、劣质提示词改错、长文档优化、个人模板库）
- 知识库与 RAG（文档上传/切片/检索测试、风险判定强制绑定知识库）
- AI 数据分析（年报解析、标准化清洗、预设风险规则、可视化看板）
- AI 文生文、AI 文生图、AI 生成 PPT
- 智能体与工作流编排（可视化节点、单步调试、DAG 保存）
- AI 合规风险校验（无依据表述、来源缺失、风险等级误判、合规声明）

[在线访问](https://hy-eep.github.io/financial-audit-ai-workbench/)

## 使用方式

1. 用最新版 Microsoft Edge 或 Google Chrome 打开在线页面；
2. 首次打开会弹出分章节使用教程；
3. 点击右上角“DeepSeek 未配置”填写自己的 DeepSeek API Key；
4. 点击右上角“未连接本地文件夹”，选择一个本地文件夹，工作台会在其中创建 `.work_table` 目录，用于保存知识库资料、分析文件与各模块产出；
5. 详细说明见 [USAGE.md](USAGE.md)。

## 重要说明

- 本页面是**纯前端静态站点**，没有后端服务。所有业务数据默认保存在访客自己的浏览器中，`.work_table` 也创建在访客自己授权的本地文件夹中，不会上传到服务器。
- **不要在网页源代码或本仓库中写入 DeepSeek API Key**。请由每位使用者自行在页面设置中填写；API Key 仅保存在其本机浏览器 localStorage 中。
- 浏览器直接调用 DeepSeek API 可能受 CORS 限制。如需统一提供 API 或公网使用，建议增加服务端代理，并在代理侧保存 Key、限制调用额度。
- 使用 Chrome/Edge 的 File System Access API 写本地文件夹需要 HTTPS 安全上下文，并需用户点击授权。
- 所有 AI 输出须经人工复核；风险判定类功能必须绑定有效知识库，禁止凭空输出结论。
- 关闭网页时会清空本次业务数据，但保留 DeepSeek 配置与本地文件夹授权（IndexedDB）。`.work_table` 中已保存的本地文件不会被删除。

## 本地打开

直接打开 `index.html` 即可使用；建议使用最新版 Edge / Chrome。若需要联网调用 DeepSeek，请确保网络可访问 API 地址，或在设置中配置自己的代理 Base URL。

## 浏览器兼容

推荐 Chrome / Edge 最新版。Firefox、Safari 可能不支持本地文件夹写入 API；其他功能仍可使用，但产出只能通过下载保存。
