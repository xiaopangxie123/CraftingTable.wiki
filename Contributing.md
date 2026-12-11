# 参与贡献

## 技术栈与环境要求

- **桌面框架**：Tauri 2 + Rust stable
- **前端**：Vue 3 + TypeScript + Vite + Pinia
- **样式**：原生 CSS 变量（不引入 Tailwind）
- **Rust 关键依赖**：`rusqlite`（bundled）、`arboard`、`sha2`、`window-vibrancy`、`windows`、`tauri-plugin-global-shortcut` / `notification` / `log` / `drag` / `dialog` / `opener`、`reqwest`（rustls）、`axum` + `tokio`、`rand`
- **Markdown**：`marked` + `dompurify`（渲染前净化，防注入）

环境要求：

- Windows 10 1809+ 或 Windows 11
- Node.js 20+ 与 npm
- Rust stable（通过 [rustup](https://rustup.rs/) 安装）
- Visual Studio Build Tools（MSVC 工具链）
- WebView2 Runtime

安装 Rust 时若使用 `--no-modify-path`，需要手动把 `%USERPROFILE%\.cargo\bin` 加入 `PATH`，并重新打开终端。

## 项目结构

```
CraftingTable/
├── index.html                 # 前端入口
├── CHANGELOG.md               # 更新日志
├── public/
│   ├── sentinel.html          # 右边缘感应窗口（透明静态页）
│   ├── edge-hint.html         # 拖拽虚线提示窗口（透明静态页）
│   └── tray-menu.html         # 托盘右键菜单（透明静态页）
├── src/
│   ├── main.ts                # Vue 挂载、Esc 隐藏、拖入光标处理
│   ├── App.vue
│   ├── styles.css             # 主题变量与全局样式
│   ├── features/
│   │   ├── shell/             # 标题栏、Tab、设置面板、拖入事件
│   │   ├── notes/             # 备忘（临时/永久/升华/导出/AI/分类）
│   │   ├── files/             # 文件存放台（上限/批量删除/分享）
│   │   ├── clipboard/         # 剪贴板历史
│   │   ├── actions/           # 自定义功能按键（命令/网页/文件）
│   │   └── settings/          # 设置面板（主题/快捷键/AI/宏/共享/习惯）
│   ├── lib/                   # invoke 封装、类型、Markdown、i18n
│   └── stores/                # Pinia：ui / settings / notes
├── src-tauri/
│   ├── src/
│   │   ├── commands/          # window / notes / files / clipboard / quick_actions / settings / storage / autostart / ai / ocr / macros / share / shutdown / dragdrop / habit
│   │   ├── services/          # 剪贴板监听、边缘悬停与预览轮询
│   │   ├── db.rs              # SQLite 迁移与访问（user_version=11）
│   │   ├── i18n.rs            # 后端文案语言状态
│   │   ├── state.rs           # 共享状态、内存临时便签与数据目录配置
│   │   └── lib.rs             # 启动、插件、窗口初始化、命令注册
│   ├── capabilities/default.json
│   ├── tauri.conf.json
│   └── Cargo.toml
├── vite.config.ts
├── tsconfig.json
├── eslint.config.js
└── package.json
```

## Tauri 命令清单

| 模块 | 命令 |
| --- | --- |
| files | `list_files`、`open_file`、`files_limit`、`import_paths`、`clear_files`、`delete_file`、`delete_files`、`undo_last`、`prepare_cut`、`finish_cut`、`get_drag_icon` |
| notes | `list_notes`、`create_note`、`save_note`、`delete_note`、`delete_notes`、`list_temp_notes`、`create_temp_note`、`update_temp_note`、`delete_temp_note`、`promote_temp_notes`、`export_note_markdown` |
| ai | `ai_test_connection`、`ai_suggest_notes`、`ai_group_files`、`ai_apply_tags`、`ai_apply_categories`、`ai_apply_merge` |
| settings | `get_settings`、`save_setting` |
| storage | `get_storage_info`、`migrate_storage`、`restart_app` |
| autostart | `set_auto_start` |
| clipboard | `list_clipboard`、`copy_clipboard`、`clear_clipboard` |
| macros | `list_macros`、`create_macro`、`update_macro`、`delete_macro`、`set_macro_enabled`、`run_macro` |
| share | `start_share`、`stop_share_file`、`stop_share`、`get_share_status` |
| quick_actions | `list_quick_actions`、`create_quick_action`、`update_quick_action`、`delete_quick_action`、`run_quick_action` |
| habit | `record_habit_view`、`get_habit_summary`、`clear_habit_stats` |
| window | `toggle_main_window`、`hide_main_window`、`pin_main_window`、`update_shortcut` |

## 开发与构建

安装依赖：

```bash
npm install
```

开发：

```bash
npm run tauri dev
```

开发模式下 Vite 固定监听 `http://localhost:1420`（`strictPort`），Tauri 通过该地址加载前端。

常用脚本：

```bash
npm run dev         # 仅启动 Vite 前端
npm run build       # vue-tsc 类型检查 + 生产构建
npm run lint        # ESLint
npm run tauri dev   # 启动完整桌面应用（开发）
npm run tauri build # 构建发布产物
npx tauri build --no-bundle # 只编译可执行文件，跳过安装包
```

> 发布构建必须使用 `npm run tauri build` 或 `npx tauri build --no-bundle`。不要直接执行 `cargo build --release`：缺少 `tauri/custom-protocol` 时会生成加载 `http://localhost:1420` 的开发态二进制，脱离 Vite 后主界面会显示连接被拒绝。

静态检查：

```bash
cd src-tauri
cargo check
cargo clippy -- -D warnings
cargo test --no-run
```

前端提交前至少执行：

```bash
npm run build
npm run lint
```

## 手动验收清单

### 基础与窗口

1. 启动应用，确认托盘图标出现、主面板显示。
2. 按 `Alt+Space`，确认面板出现且当前窗口不失焦；再按一次隐藏。
3. 隐藏后把鼠标移到屏幕右侧中间，确认面板正常呼出、无灰色首帧；移开自动收起；再次呼出后点击窗口内部，确认移开不收起；在右侧上方 / 下方悬停确认不触发。
4. 在设置中把边缘宽度改为 20、延迟改为 500ms，验证停留不足不呼出、停留达标才呼出。
5. 拖动文件靠近右侧中间，确认出现虚线触发框；拖入后窗口呼出并可导入；停止拖拽后虚线框消失。
6. 右键托盘图标，依次打开「备忘 / 文件 / 剪贴板 / 自定义功能 / 设置」；左键托盘图标确认完全打开窗口。
7. 确认窗口呼出无位移动画，显示稳定。

### 备忘

8. 新建临时便签并输入 Markdown，确认只出现在临时列表；重启后临时列表为空。
   - 设置停留时间 1 小时，确认列表与编辑器显示时长；到期后变灰并出现「已到期」，提示条可升华 / 另存为 / 丢弃。
   - 开启「AI 识别停留时间」后修改一条临时便签（正文含「1小时后」这类时间），停止输入 3 秒，确认出现识别结果且需手动采用；把时间改成「3小时后」，确认建议随之更新。
9. 升华一条临时便签，确认它从左侧消失并出现在右侧永久列表；重启后仍在。
   - 批量删除：勾选多条临时便签点「删除 N」，确认出现内联确认；确认后一次性移除，若删除当前选中项则自动切到相邻便签。
10. 对永久便签「另存为」，确认生成 `.md` 且便签仍在永久列表。
11. 有临时便签时通过托盘关闭应用，确认弹出提醒；选「否」保持运行，选「是」退出。
12. 有临时便签时执行关机 / 注销，验证原生三选一提示的「是 / 否 / 取消」；取消后确认主界面与托盘菜单正常显示。

### 文件与剪贴板

13. 拖入一个文件，确认窗口吸顶居中、出现描边，松手后出现条目。
14. 一次拖入 11 个文件，确认只导入前 10 个并通知；分多次少量拖入不被累计拦截。
15. 勾选多个文件批量删除，确认列表更新且 `Ctrl+Z` 可撤销。
16. 在外部修改源文件后拖出，确认目标文件是最新内容；点击条目确认打开源文件，删除条目确认源文件仍在。
17. 复制文本，确认剪贴板出现记录；重复复制相同内容，确认只有一条。
   - 在剪贴板条目点击「存为便签」，确认新临时便签内容一致，且自动切到备忘页并聚焦编辑器。
   - 在便签编辑器点击「推入剪贴板」，确认正文进入剪贴板历史并已写入系统剪贴板，其他软件可直接粘贴；空便签时按钮不可用。

### AI、宏与分享

18. 配置 AI 端点与模型，测试连接；对便签点击「AI 整理」，确认标签、分类、合并与升华建议仅在勾选确认后应用；应用后列表显示分类和 `#标签`，相同分类归入同一分组。
   - OCR：在设置中启用并配置视觉模型端点、模型与 Key；点击「识图」选择本地图片，确认识别文字自动写入一条新的临时便签；关闭 OCR 后再次点击「识图」，确认提示先启用且不发起请求。
   - 右键 AI：在便签正文右键选择「AI 续写」，确认新内容追加到末尾且原文不变；再选择「AI 优化描述」，确认正文被替换为通顺版本；关闭 AI 后右键项应置灰。
19. 新建宏并录制快捷键，添加「写临时便签」动作；重启后按快捷键，确认临时列表出现新便签。
20. 勾选文件点「分享所选」，在同网段另一设备打开链接：开启「仅可下载一次」时再次访问失效；关闭后可重复下载；开启「永久有效」时不会自动过期。
21. 点击单个文件行的分享按钮，确认该文件获得独立链接，且原有分享链接仍可用。

### 自定义、设置与习惯

22. 添加执行命令、网页、文件路径三类自定义功能，分别执行；切换大图标视图确认点击即执行；编辑与删除后重启确认数据保留。
23. 在设置中切换深色主题并重启，确认主题保持；切换主题色，确认按钮、选中态和高亮立即变色，重启后保持；改绑快捷键，确认旧快捷键失效、新快捷键生效。
24. 开启「开机自动启动」，重启 Windows 后确认应用自动进入托盘；关闭后确认启动项被移除。
25. 开启习惯统计，切换四个视图并执行操作，确认摘要更新；关闭后不再增长；清空后归零。
26. 习惯提示：确认需要「同一小时累计 ≥5 次且覆盖 ≥3 天」的数据才会触发；窗口隐藏时每天最多一次，关闭提示后不再出现。
27. 在设置中关闭 / 开启「仅可下载一次」和「永久有效」，重新开始分享，确认链接行为与有效期文案随之变化；开启「公网分享」并填写 `https://example.com` 这类地址后重新分享，确认链接改用该前缀，填写非法地址时应提示保存失败。
28. 在文本输入框中右键，确认出现剪切 / 复制 / 粘贴 / 全选，且不出现 WebView 默认菜单；在空白区域右键确认无菜单。

### 语言、标题与数据目录

29. 在设置中切换 English，确认主界面、设置项与托盘右键菜单均变为英文；切回中文确认恢复，重启后语言保持。
30. 修改便签标题并重启，确认自定义标题保留；切换到其他便签再切回并编辑正文，确认标题不被覆盖；清空标题后编辑正文，确认标题按首行自动更新。
31. 在「设置 → 数据存储」选择新目录并迁移，确认应用重启后便签、剪贴板与设置完好，旧数据库仍保留。
32. 再次迁移并勾选「迁移成功后删除旧数据」，确认重启后旧数据库文件被清除。

## 已知限制与后续规划

- 仅支持 Windows 10/11；macOS / Linux 未适配（关机钩子在非 Windows 平台仅记录降级日志）。
- 公网隧道仅保存配置与展示状态，不会发起任何公网连接。
- 局域网分享的下载次数与有效期按分享会话统一配置，不支持单个文件单独设置。
- 当前版本不做：文件升华、把文件移动到永久目录、公网隧道实际连接、云同步、移动端、加密笔记、插件市场。
- 临时便签退出即丢失是刻意设计，不视为缺陷；需要长期保留时使用「升华」或「另存为」。

## 常见问题

**`npm run tauri dev` 报 `cargo metadata ... program not found`？**

Rust 未加入 `PATH`。把 `%USERPROFILE%\.cargo\bin` 加入用户环境变量 `PATH`，重启终端后重试。

**Vite 端口冲突？**

默认使用 1420 且 `strictPort: true`。关闭占用端口的进程，或临时修改 `vite.config.ts` 与 `src-tauri/tauri.conf.json` 中的 `devUrl`（两者需一致）。

**窗口没有圆角 / 圆角外有直角？**

Windows 11 由 DWM 圆角裁剪；Windows 10 使用系统默认窗口形状。若亚克力不可用，会降级为半透明背景。
