# checkin-hub-rs-yuexiuhui

[checkin-hub-rs](https://github.com/SamProjects/checkin-hub-rs) 的**越秀会**签到模块，由 `go_YueXiuHui_Sign` 移植为纯 QuickJS 插件，零外部依赖。

## 功能特性

- 直接解析抓包复制的 `curl` 命令（支持 `-X` / `-H` / `-d` / `--data-raw`）。
- 支持多账号配置与自定义账号备注（`备注::curl ...`）。
- 自动记录连续失败天数，连续 2 天以上失败在通知中标出警告。

## 在 checkin-hub-rs 中订阅使用

1. 在 `checkin-hub-rs` Web UI 的 **订阅管理** 中添加订阅：
   - 订阅名称：`checkin-hub-rs-yuexiuhui`
   - 仓库地址：`https://github.com/SamProjects/checkin-hub-rs-yuexiuhui`
2. 点击 **同步**，系统会自动将脚本拉取到 `plugins/checkin-hub-rs-yuexiuhui/` 并创建定时任务。
3. 在 **环境变量** 中添加 `YUEXIUHUI_CURL`：
   - 单账号：直接粘贴抓包复制的完整 `curl` 命令（或加备注：`SamGor::curl 'https://...' -H '...'`）。
   - 多账号：可以在环境变量里**新建多条同名 `YUEXIUHUI_CURL`**，或者在同一个变量里按行分隔。
