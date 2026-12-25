# 数据存储与迁移

## 数据位置

所有数据默认保存在本机：

```
%APPDATA%\com.craftingtable.app\
├── craftingtable.db      # SQLite：notes / files / clipboard / macros / settings / quick_actions / habit_events
├── storage.json          # 自定义数据目录配置（迁移后才会生成）
├── files\                # 旧版本文件副本目录（索引模式不再写入）
├── images\               # 便签正文插入的图片（Markdown 中引用为 images/xxx.png）
├── trash\                # 剪切 / 清空 / 删除操作的会话内备份
└── logs\                 # 运行日志
```

- 可在「设置 → 数据存储」中把数据库迁移到其他目录；`storage.json` 始终留在默认应用数据目录，用于记录自定义位置。
- 迁移会复制 SQLite 数据库与 `images` 目录；日志仍写入默认应用数据目录。可选在下次启动时删除旧数据库与旧图片目录。
- 「设置 → 数据存储 → 删除数据」可选择只删数据库、只删图片或全部删除，选择后需二次确认；删除数据库或全部数据会关闭连接、删除数据库文件并自动重启重新建库，只删图片会清空 `images` 目录内容。
- 临时便签只存在内存，不写入磁盘；退出、崩溃或断电即丢失，这是刻意设计。
- 从文件列表删除 / 清空只移除索引；Shift 拖出为移动操作。

## 隐私

- 默认不发起任何对外网络请求。
- AI 仅在用户显式触发时，把所选便签正文或文件名发送到用户配置的端点；不发送其他本地数据。API Key 与收取访问密码以明文保存在本地 SQLite，请自行评估设备安全。
- 文件分享只在本机启动 HTTP 服务；默认生成局域网链接，配置公网地址后仅替换链接前缀，下载仍由本机提供，不经过第三方服务器。
- 剪贴板监听只读取文本内容；内容仅写入本地数据库。
- 习惯数据只存本地 SQLite，不上传、不联网。
- 拖入文件只保存路径索引，原始文件位置与内容不变。

## 数据库迁移

数据库默认位于 `%APPDATA%\com.craftingtable.app\craftingtable.db`，可在设置中迁移到其他目录。使用 `PRAGMA user_version` 顺序迁移，当前版本为 **19**。

| 版本 | 变更 |
| --- | --- |
| v1 | `notes` / `files` / `clipboard` / `settings` 四张表、索引与默认设置 |
| v2 | `notes.tags`、`macros` 表、AI / 分享 / 边缘 / 习惯相关默认设置 |
| v3 | `quick_actions` 表（自定义功能） |
| v4 | 文件中转改为索引模式，`stored_path` 指向源文件 |
| v5 | `habit_events` 表与习惯提示设置 |
| v6 | 分享「仅可下载一次」「永久有效」设置 |
| v7 | `notes.category` 分类字段 |
| v8 | 开机自启设置 `auto_start` |
| v9 | 触发区垂直偏移 `edge_zone_offset_percent`、界面缩放 `ui_scale_percent` |
| v10 | 主题强调色设置 `accent_color` |
| v11 | 界面语言设置 `language` |
| v12 | 自动检查更新设置 `update_check_enabled` |
| v13 | AI 判断临时便签停留时间设置 `ai_ttl_enabled` |
| v14 | `files.child_count` 文件夹内部文件数量；文件夹拖出方式 `folder_drag_mode` |
| v15 | `files.source_mtime` 源文件修改时间基线，用于检测外部修改 |
| v16 | `notes.pinned` 便签置顶标记 |
| v17 | `receive_enabled` 收取开关默认值（关闭） |
| v18 | `receive_port` 收取服务端口默认值（8788） |
| v19 | `receive_password_enabled` / `receive_password` 收取密码保护默认值（关闭、空） |

主要表：

- `notes`：永久便签（标题、正文、标签、分类、置顶标记、时间戳）。
- `files`：文件索引（名称、源路径、大小、是否目录、文件夹内部文件数量、源文件修改时间、导入时间）。
- `clipboard`：剪贴板文本与哈希。
- `macros`：自定义宏与动作 JSON。
- `quick_actions`：自定义功能按钮。
- `settings`：键值配置。
- `habit_events`：本地习惯事件摘要。

迁移脚本可重复执行；设置缺失或值损坏时回退默认值并记录日志，不阻断启动。

## 配置项

设置持久化在 SQLite `settings` 表：

| 键 | 默认值 | 说明 |
| --- | --- | --- |
| `language` | `zh-CN` | 界面语言：`zh-CN` / `en-US` |
| `global_shortcut` | `Alt+Space` | 全局呼出快捷键 |
| `theme` | `system` | `system` / `light` / `dark` |
| `accent_color` | `#6c5ce7` | 主题强调色，格式 `#RRGGBB`；浅色 / 深色下自动派生悬停与浅底颜色 |
| `auto_start` | `false` | 登录 Windows 后自动启动；写入当前用户注册表 Run 项 |
| `update_check_enabled` | `true` | 启动时检查 GitHub 最新 Release |
| `clipboard_limit` | `100` | 剪贴板历史保留条数 |
| `clipboard_auto_paste` | `false` | 点击历史后是否自动粘贴到之前的前台窗口 |
| `ai_enabled` | `false` | AI 整理总开关 |
| `ai_endpoint` | 空 | OpenAI 兼容接口地址，如 `https://api.openai.com/v1` |
| `ai_model` | 空 | 模型名，如 `gpt-4o-mini` |
| `ai_api_key` | 空 | API Key；留空表示端点无需鉴权 |
| `ai_ttl_enabled` | `false` | AI 推荐临时便签停留时间开关，默认关闭以节省 Token |
| `ocr_enabled` | `false` | 云端 OCR 总开关 |
| `ocr_endpoint` | 空 | OCR 视觉模型接口地址（OpenAI 兼容），如 `https://api.openai.com/v1` |
| `ocr_model` | 空 | OCR 视觉模型名，如 `gpt-4o-mini` |
| `ocr_api_key` | 空 | OCR 接口 API Key；留空表示端点无需鉴权 |
| `share_port` | `8787` | 文件分享端口，范围 1024–65535 |
| `receive_port` | `8788` | 收取服务端口，范围 1024–65535；修改后立即重启收取服务 |
| `receive_password_enabled` | `false` | 收取页面密码保护开关；开启时密码不能为空 |
| `receive_password` | 空 | 收取页面访问密码，最长 128 字符；修改后立即生效 |
| `share_ttl_minutes` | `30` | 批量分享默认有效期，范围 1–1440 分钟；单文件分享可单独指定 |
| `share_one_time` | `true` | 分享链接是否仅可下载一次 |
| `share_permanent` | `false` | 分享是否永久有效 |
| `share_tunnel_enabled` | `false` | 公网分享开关，开启后链接使用 `share_tunnel_url` |
| `share_tunnel_url` | 空 | 公网地址（需以 http:// 或 https:// 开头），仅替换链接前缀，不发起连接 |
| `edge_sense_width` | `8` | 右边缘感应区宽度，范围 1–64px；修改后立即生效 |
| `edge_trigger_delay_ms` | `150` | 边缘悬停触发延迟，范围 0–2000ms；修改后立即生效 |
| `edge_zone_offset_percent` | `0` | 触发区相对垂直中心的偏移，范围 -40–40（%）；负数上移、正数下移 |
| `ui_scale_percent` | `100` | 主窗口与触发区缩放，范围 80–140（%）；同步缩放窗口尺寸与界面内容 |
| `habit_stats_enabled` | `false` | 本地习惯统计总开关 |
| `habit_hint_enabled` | `true` | 使用习惯提示开关 |
| `folder_drag_mode` | `zip` | 文件夹拖出方式：`zip` 用 7z.dll 现场打包 / `structure` 保持原结构复制 |
