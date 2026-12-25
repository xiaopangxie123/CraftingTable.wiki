# 架构概览

## 前端

- 单窗口多视图，不使用 `vue-router`；由 Pinia `ui` store 管理当前 Tab。
- `src/features/*` 与 Rust `commands/*` 基本一一对应，降低跨层查找成本。
- `src/lib/api.ts` 统一封装 `invoke`，`src/lib/types.ts` 维护前后端共享结构。
- 主窗口是无边框、透明、置顶、右侧停靠窗口；面板呼出时直接显示，不做渐显或位移动画。
- 四个主界面用 `<Transition :name="viewTransition" mode="out-in">` 包住 `KeepAlive` 缓存的视图组件；`AppShell` 依据 Tab 顺序设置 `view-forward` / `view-backward`，切换时按方向左右滑动并淡入淡出（160ms），不改变缓存与状态。
- 便签 ↔ 剪贴板互转（推入剪贴板 / 存为便签）由 `ui` store 的 `viewFx = 'jump'` 标记，切换时改用 `view-jump`（放大模糊 + 强调色光晕扫过），标记读完即清空；剪贴板页通过 `clipboardPulse` 刷新并高亮最新条目。设置面板的分类切换同样用 `<Transition mode="out-in">` 包住以 `settingsCategory` 为 key 的内容容器，方向由分类顺序决定（`settings-forward` / `settings-backward`），与主界面时长一致。
- 便签置顶不做列表重排过渡（跨分组会重建 DOM），而是用 FLIP：操作前记录各行 `getBoundingClientRect().top`，`nextTick` 后用 WAAPI 从旧位移到新位（280ms），被置顶行临时提高层级以便滑过其他行；`prefers-reduced-motion` 时整个 FLIP 跳过。整行列表由 `<TransitionGroup name="note-row">` 包裹，删除时该行脱离文档流淡出左移、其余行通过 `-move` 平滑补位。
- 行 / 卡片 / 确认条 / 错误条 / 对话框的入场动画统一定义在 `src/styles.css` 末尾（`fade-row-in`、`slide-down-in`、`overlay-fade-in`、`dialog-pop-in`），组件只在自己的选择器里加 `animation`，不额外改模板；系统开启「减少动态效果」时由 `prefers-reduced-motion` 统一关闭。

## Rust 后端

- 启动时打开 SQLite、执行版本化迁移、加载设置、注册全局快捷键与托盘。
- 首次启动在打开数据库前以「数据库文件尚不存在」判定，记入 `AppState.first_launch`；`take_first_launch` 读取并消费该标记，`WelcomeDialog` 据此弹出欢迎提示并调用 `show_main_window` 主动显示主窗口。判定不写额外设置项，已有数据库的升级用户不会触发。
- 命令层负责参数校验、数据库读写与系统交互；服务层负责后台轮询（边缘感应、剪贴板监听）。
- 临时便签保存在内存状态中；永久便签、文件索引、剪贴板、宏、设置、自定义功能与习惯事件保存在 SQLite。

## 窗口与边缘感应

- `main`：主面板。
- `sentinel`：屏幕右侧中间的透明感应窗口，非拖拽状态鼠标穿透；按住左键时临时关闭穿透，以便接收文件拖放。
- `edge-hint`：拖动文件时显示的透明虚线提示窗口，点击穿透、置顶、初始隐藏；由 Rust 直接控制显示 / 隐藏。
- `tray-menu`：自绘托盘右键菜单窗口，无边框、置顶、实底，启动时隐藏。
- 后台线程每 50ms 轮询鼠标状态：
  - 判断左键是否按下，维护 sentinel 的穿透状态；
  - 光标进入右侧设定位置（可上下偏移）的触发区并停留达到延迟后临时呼出主窗口；
  - 拖拽时在触发区附近显示虚线提示；
  - 处理窗口外长按隐藏、预览移开收起与前台窗口记录。

> 提示窗口的显示和隐藏都走 Win32（`ShowWindow` / `SetWindowPos`），避免 Tauri 内部可见状态与 Win32 显示状态不同步导致「虚线框不消失」。

## 文件中转

- 拖入只保存 `original_path` 索引，`stored_path` 与源文件保持一致，不复制内容；文件夹导入时递归统计 `child_count`，面板展示内部文件数量。
- 拖出通过 `@crabnebula/tauri-plugin-drag` 读取源文件；Shift 拖出为剪切，成功后删除索引。
- 文件夹拖出默认走 `prepare_drag_path`：调用 `services/sevenzip.rs` 用随包的 `7z.dll`（运行时 `CreateObject` 动态加载，手写 `IOutArchive` / `IArchiveUpdateCallback` / `ISequentialOutStream` COM 接口）打包到数据库目录的 `drag-zip\`，拖出的是生成的 zip；设置 `folder_drag_mode = structure` 时直接返回源文件夹路径。
- 删除 / 清空只移除索引；会话内备份到 `trash\`，支持 `Ctrl+Z` 撤销。
- 前端每 3 秒调用 `check_file_sources`：普通文件对比 `source_mtime` 得出「已更新 / 已丢失」，文件夹递归刷新 `child_count`；打开或拖出文件时刷新基线。

## 文件分享

- 单进程内使用 `axum` 启动 HTTP 服务，默认 `0.0.0.0:8787`。
- 分享会话持有文件列表与每个文件的随机 token；每个文件生成独立下载链接。
- 生成链接时读取 `share_tunnel_enabled` / `share_tunnel_url`：开启且地址有效（http/https）时以公网地址为前缀，否则回退为局域网地址；软件本身不建立任何隧道。
- 已有未过期会话时，新增文件会追加到同一会话，旧链接保持有效。
- 下载时校验 token、过期时间与「仅可下载一次」标记；一次性模式下首次成功后标记已使用并通知前端。
- `expires_at = 0` 表示永久有效；停止分享或应用退出时关闭服务。

## 收取

- 独立于文件分享，用 `axum` 在 `0.0.0.0:<receive_port>`（默认 8788，可在设置中修改，范围 1024–65535）起一个极简 HTTP 服务：`GET /` 返回内嵌的移动端友好页面，`POST /receive` 接收纯文本。
- 开启密码保护（`receive_password_enabled`）时，页面注入密码输入框，`POST /receive` 改为 JSON `{ text, password }`，密码不匹配返回 401；未开启时保持纯文本提交，无需密码。
- 收到的文本按 20000 字符截断，写入内存临时便签（负数 id），并发送 `temp-notes-updated` 事件与系统通知。
- 请求体上限 64 KB；默认无鉴权，仅建议在可信网络内开启（可开启密码保护）；设置中开启后随应用启动，关闭时通过 oneshot 通道优雅退出。
- 展示地址时复用 `share_tunnel_enabled` / `share_tunnel_url`：开启且地址有效时显示公网地址，否则显示局域网地址（使用当前收取端口）。

## AI 整理

- 仅在用户显式操作时创建请求；使用 OpenAI 兼容的 Chat Completions 接口，超时 25 秒。
- 请求只包含所选便签的标题 / 正文 / 标签 / 分类，或文件名；不发送其他本地数据。
- 返回结果经过校验、去重与截断：标签每条 1–3 个，分类每条 1 个、最多 32 字符。
- 应用顺序：分类 → 标签 → 合并 → 升华；合并时保留首个非空分类。
- 文件分组只改变前端展示分组，不移动或删除文件。

## 云端 OCR

- 实现在 `commands/ocr.rs`，仅在用户点击「识图」或在便签列表按 `Ctrl+V` 时读取图片，并转换为 `data:<mime>;base64,...` 的 `image_url` 发送。
- `ocr_image` 读取本地文件；`ocr_clipboard_image` 通过 arboard 读取剪贴板图片并编码为 PNG，两者复用同一请求与错误处理逻辑。
- 复用 OpenAI 兼容 Chat Completions 接口；请求超时 45 秒，单图上限 10 MB，仅接受 PNG / JPG / WEBP / GIF / BMP。
- 配置在进入异步请求前读取并释放数据库锁；图片不写入数据目录、不入库，识别结果由前端写入临时便签。
- 401 / 403、404、413、429、超时与非法响应均返回可读错误并写日志；日志不记录 Base64 图片内容。

## 便签图片

- 实现在 `commands/images.rs`：`save_image_data` 保存粘贴事件传入的 data URL，`save_clipboard_image` 通过 arboard 读取剪贴板图片并编码为 PNG；两者都写入数据目录 `images/` 并返回 `images/<文件名>` 相对路径。剪贴板图片读取逻辑由 `clipboard_image_png` 与云端 OCR 共用。
- 前端在编辑区 `Ctrl+V` 时检查 `paste` 事件里的图片文件（剪贴板同时有文本时走普通粘贴）；右键菜单「粘贴」在剪贴板没有文本时通过 `registerPasteHandler` 交给便签页调用 `save_clipboard_image`。两者都在光标处插入 `![image](images/xxx.png)`。
- 预览渲染后由前端把 `images/<单层文件名>` 的相对 `src` 改写为 `convertFileSrc(数据目录/images/<文件名>)`；启动时通过 `asset_protocol_scope().allow_directory` 放行当前 `images` 目录，并限制文件名不得包含路径分隔符。
- 迁移数据目录时递归复制 `images` 目录；选择删除旧数据时旧图片目录登记到下次启动清理（清理逻辑支持整目录删除）。
- `commands/storage.rs` 的 `delete_app_data` 支持删除数据库 / 图片 / 全部：删除数据库时先关闭连接并删除库文件（含 `-wal` / `-shm`），随后由前端触发重启重新建库；删除图片只清空 `images` 目录内容并保留目录本身。
