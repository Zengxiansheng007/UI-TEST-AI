# GitHub Issues

本项目的规格和工单存放在 Zengxiansheng007/UI-TEST-AI。
配置 GitHub 或发布规格、工单前，若用户未指定仓库，先让用户选择。
远程地址仅供推荐。每次操作显式传入已确认的 owner/repo。

优先使用已认证的 Codex GitHub 连接器。使用已登录的 gh 时指定
`--repo Zengxiansheng007/UI-TEST-AI`。仓库内不保存凭据。
读取需要 Metadata 和 Issues 读权限，修改工单和标签需要 Issues 写权限。

发布前查询已有工单，避免重复。读取时包含正文、标签和评论。
优先使用原生子工单和依赖关系。不可用时在正文写 `Part of #编号`
和 `Blocked by: #编号`。所有阻塞工单关闭后才能开始。
关闭工单前先评论说明原因，写入后回读核对。

**PRs as a request surface: no.**
