# 代码审计控制台修复 · 截图（2026-12-03）

分支 `fix/codescan/audit-console-fixup`，基于
`origin/feat/codescan/audit-console-redesign@bbcdc7673`，HEAD `6c93f3fe6`。

数据来源：本地 Dev 栈与真实扫描（Apache shiro，Java，154 问题 / 57 文件）。

除标注外均为 1440×900；`06`、`14` 为 1000×900；`02` 为 2x 裁剪；`07`–`09` 为页头裁剪。

| 文件 | 页面 / 改动 |
| --- | --- |
| 01-dashboard-overview.png | 工作台总览，最近批次为普通文字色 |
| 02-dashboard-batch-link.png | 最近批次 hover 下划线（2x 裁剪） |
| 03-scan-center-list.png | 扫描中心，批次徽标与详情为整页链接 |
| 04-scan-detail-overview.png | 扫描详情整页首屏，无抽屉 |
| 05-scan-detail-cards.png | 扫描结果、执行情况、任务信息总结卡 |
| 06-scan-detail-1000.png | 扫描详情 1000 宽，无横向溢出 |
| 07-breadcrumb-scan-center.png | 面包屑：扫描中心 › 扫描详情 |
| 08-breadcrumb-project.png | 面包屑：项目详情 › 扫描详情 |
| 09-breadcrumb-audit.png | 面包屑：扫描结果 › 扫描详情 |
| 10-audit-results-list.png | 扫描结果表列宽与零值样式 |
| 11-audit-language-filter.png | 语言筛选分层 popover |
| 12-audit-workbench.png | 审计工作台三栏与头部元数据 |
| 13-audit-sidebar-collapsed.png | 工作台侧栏临时折叠 |
| 14-audit-1000.png | 审计工作台 1000 宽 |
| 15-risk-evidence.png | 证据链：路径、节点与数据流 |
| 16-batch-disposition.png | 批量处理弹窗 720px、三列结论 |
| 17-assignment.png | 分配负责人弹窗 |
| 18-projects-applications.png | 项目与应用，224px 应用侧栏 |
| 19-create-project-source-ok.png | 新建项目：源码可用、自动命名 |
| 20-create-project-source-fail.png | 新建项目：源码不可用、重试 |
| 21-project-detail-latest.png | 项目详情最新扫描链接 |
| 22-project-detail-batches.png | 项目批次表 #N 链接 |
| 23-rule-management.png | 规则管理密度与目录树 |
