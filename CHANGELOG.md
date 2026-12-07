# Changelog

## 1.0.0 — 2026-12-07

首个可核对的版本点。此前仓库无 Tag / Release，`git pull` 不会自动更新本机已安装副本；从本版本起，安装者可按 Tag 判断自己装的是哪一版。

### 包含的技能

- `ai-table-datasource-plugin-generator`（metadata.version 1.0.0）：为钉钉 AI 表格生成数据源同步插件——前端配置页、sheet_meta/records 服务端接口、请求签名校验、数据库或 API 数据适配器。普通 Excel 处理和 AI 字段、边栏插件不在范围内。
- `feishu-bitable-data-sync-plugin-generator`（metadata.version 1.0.0）：为飞书多维表格生成数据同步连接器插件——配置前端、meta.json、table_meta/records 接口、飞书请求验签、数据库或 API 适配代码。用于外部系统单向同步到飞书 Base；不用于钉钉插件、普通 Excel 处理或飞书侧边栏插件。

### 已知限制

- 两个生成器分别按对应平台开发指南制作，飞书与钉钉的 SDK、签名、字段枚举和分页结构不同，不能互换。
- 示例为本地验证过的原创工程；真实数据源接入与对应宿主联调按具体需求完成。
- 仓库版本与本机已安装版本互相独立：更新时先拉取仓库、检查差异，再同步整个技能目录并保留自己的修改。
