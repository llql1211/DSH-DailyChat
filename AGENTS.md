# AGENTS.md

本文件适用于整个仓库；用户当前明确指令优先于本文件。

## 仓库功能

DSH 插件，把「新会话」拆成两种模式：

- 日常（聊天）：侧边栏胶囊左半或 `Ctrl+Alt+D` 进入，固定跑包内的 `daily` 预设——人格 + 联网检索 + 提问 + 本地文件读写（`read`/`write`/`edit`/`glob`/`grep`）+ 上下文压缩，没有 Shell、计划模式、待办与子代理；会话固定在 `<DSH_HOME>/daily-chat` 工作区，侧边栏用独立的日常会话列表（置顶、归档、三档视图筛选、相对时间、悬停行操作）替代原生工作区浏览器。
- 工作：沿用 DSH 原生行为。

两种模式共用的新增只有回答页脚的「用时」行和模式切换快捷键（「设置 → 快捷键」可改绑）。纯客户端插件，不 fork DSH 本体，靠公开槽位注册与少量原型补丁实现，升级 DSH 一般不受影响。

## 文件分布

| 路径 | 作用 |
| --- | --- |
| `package.json` | 包名 `@local/dsh-daily-chat`、`exports`、`dsh.bundle.patch` / `dsh.client` 声明 |
| `cordis.patch.yml` | bundle patch：一行 `insert`，把本包装进 profile |
| `preset/daily.patch.yml` | `daily` 预设本体（DSH 0.1.7+ 的声明式预设），`config.plugins` 即工具与人格的组装 |
| `index.js` | Host 半：建并注册日常工作区、把日常会话锁在 `daily` 预设上、提示 0.1.6 残留预设目录 |
| `client.js` | Client 半：全部 UI、模式状态、新会话路由、项目锁定、工作模式过滤、日常会话列表、耗时行等；顶部是中英文案与常量 |
| `locale/` | 插件显示元数据（中英文标题与描述） |
| `icon.svg`、`assets/` | 插件图标与 README 截图 |
| `README.md` | 功能、安装、使用、原理、配置项与手动验证清单，主文档 |
| `docs/FORK.md` | fork 定位、基线、与官方 `chat` 预设的区别、发布约定 |
| `docs/FORK_CHANGELOG.md` | 只记 fork 相对上游的用户可见改动，发布正文由它生成 |
| `.github/workflows/release.yml` | 推 `v*` tag 时从 fork changelog 取正文并创建 GitHub Release |

## 开发要点

- 无构建步骤：`client.js` 改完刷新页面即可，不生效就重启 `dsh web`。
- 改名要同步三处：`package.json`、`cordis.patch.yml` 的 `name`、`client.js` 里 `load({ id })`（以及 profile 的 `bundles`）。
- 改预设改 `preset/daily.patch.yml`；本机临时覆盖写 profile 的 `cordis.patch.yml`（按行 id `preset-daily`）。
