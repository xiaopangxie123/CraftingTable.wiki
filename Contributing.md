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
│   │   ├── commands/          # window / notes / files / clipboard / quick_actions / settings / storage / autostart / ai / ocr / images / macros / share / shutdown / dragdrop / habit / welcome
│   │   ├── services/          # 剪贴板监听、边缘悬停与预览轮询、7z.dll 打包（sevenzip.rs）
│   │   ├── db.rs              # SQLite 迁移与访问（user_version=15）
│   │   ├── i18n.rs            # 后端文案语言状态
│   │   ├── state.rs           # 共享状态、内存临时便签与数据目录配置
│   │   └── lib.rs             # 启动、插件、窗口初始化、命令注册
│   ├── resources/             # 随包资源：7z.dll 与 7-Zip 许可证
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
| window | `toggle_main_window`、`show_main_window`、`hide_main_window`、`pin_main_window`、`update_shortcut` |
| welcome | `take_first_launch`、`open_readme` |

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
