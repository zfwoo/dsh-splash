# dsh-splash

**DeepSeek Harness 的赛博朋克启动画面。** 透视网格、CRT 扫描线、霓虹鲸鱼、逐行滚动的启动日志、与日志共用一条时间轴的进度计，最后以 CRT 塌缩收场。在 React 挂载**之前**就铺满屏幕，默认 10 秒，**按任意键或点击任意处跳过**。

[![ci](https://github.com/zfwoo/dsh-splash/actions/workflows/ci.yml/badge.svg)](https://github.com/zfwoo/dsh-splash/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MITNC--1.1-red.svg)](LICENSE)
[![node](https://img.shields.io/badge/node-%E2%89%A520-3fb950.svg)](package.json)
[![dependencies](https://img.shields.io/badge/dependencies-0-3fb950.svg)](package.json)
[![build](https://img.shields.io/badge/build-none-8b949e.svg)](package.json)

![dsh-splash](./docs/screenshot.png)

> 非官方第三方插件，与 DeepSeek 无隶属关系；鲸鱼标志的权利归其所有者。代码以源码可用的 [MITNC-1.1](LICENSE) 许可发布。见 [NOTICE.md](NOTICE.md)。

## 特性

- **在 React 挂载之前铺满屏幕**，关掉 DSH 自带的加载卡片与命令行启动的白屏
- **进度计与启动日志共用一条时间轴**：进度 = 已播时长 ÷ 动画时长，匀速 0 → 100%；日志第 n 行落在进度跨过 `n/(N+1)` 的那一刻，收场恰好落在 100%
- **随时跳过**：任意键或点击浮层任意处
- **五套霓虹配色**，其中 `mono` 跟随亮暗主题
- **独立设置页**：启用开关、配色、动画时长、兜底超时、预览、恢复默认，全部写入一个可手改的 JSON
- **零依赖、零构建**：纯 JS，没有打包步骤，不装任何 npm 包；Electron 桌面应用与 `dsh web` 共用同一份代码

## 安装

需要 DSH（`dsh` 命令行或桌面应用），Node ≥ 20。

### Web 端

```bash
dsh plugin --profile web add github:zfwoo/dsh-splash
```

`dsh plugin` 转发给 pnpm，GitHub、npm 包名、本地路径都能装。安装后若 `dsh` 报 `cannot resolve profile bundle`，执行 `node tools/link-profile.mjs web` 补链接。

### 桌面端

桌面端 profile 由 Electron 独占，`dsh plugin` 会拒绝，改为编辑 `~/.dsh/profiles/desktop/package.json`：

```jsonc
"dependencies": {
  "@local/dsh-splash": "link:/绝对路径/dsh-splash"
},
"dsh": { "profile": { "bundles": [
  "@deepseek-ai/dsh-base",
  "@deepseek-ai/dsh-web-app",
  "@deepseek-ai/dsh-desktop-host",
  "@local/dsh-splash"   // 必须放在末尾
] } }
```

```bash
node tools/link-profile.mjs desktop
```

改完**重启 DSH 桌面应用**；Web 端刷新页面即可。

### 本地开发

```bash
git clone https://github.com/zfwoo/dsh-splash.git
cd dsh-splash
dsh plugin --profile web add link:$(pwd)
node tools/link-profile.mjs web
```

> pnpm 对 `link:` 会报成功却不创建 `node_modules/<包名>`，随后 `dsh` 报 `cannot resolve profile bundle`。`tools/link-profile.mjs` 专门补这一步：幂等，任何 pnpm 命令之后可重跑。

## 使用

### 跳过

任意键、或点击浮层任意处。纯修饰键（`Shift` / `Ctrl` / `Alt` / `Meta` / `CapsLock` / `Tab`）与带修饰键的组合忽略，免得吃掉应用快捷键。跳过后删掉 `<html data-dsh-splash-state>`，内核加载卡片重新可见。

### 预览

设置页的「预览」重播整段动画（约 5.2 秒），**不受启用开关限制**；配色跟随当前选中的预设。如果宿主侧注入行尚未生效（桌面端装完未重启），预览会直接提示原因，而不是静默无反应。

### 设置页

导航里与「通用设置」同级的独立页（「启动画面」）。所有设置也可以在配置文件里手改。

| 项 | 控件 | 说明 |
|---|---|---|
| 启用启动画面 | 开关 | 关闭后不覆盖内核加载卡片（下次启动生效） |
| 霓虹配色 | 色块 chip | 五个预设，列表由宿主广播 |
| 动画时长 | 可输入数值 + 秒 | `minDurationMs`，默认 10 秒；上限 = 兜底超时 − 1 秒 |
| 兜底超时 | 可输入数值 + 秒 | `maxTimeoutMs`，默认 30 秒；下限 = 动画时长 + 1 秒 |
| 配置文件 | 只读路径 | 可直接手改，宿主下次渲染索引时读到 |
| — | 预览 / 恢复默认 | 恢复默认 = 删除配置文件 |

### 配置文件

`$DSH_HOME/dsh-splash.json`（默认 `~/.dsh/dsh-splash.json`），可只写部分字段。

| 字段 | 默认 | 说明 |
|---|---|---|
| `enabled` | `true` | `false` 时不覆盖内核加载卡片、不监听就绪 |
| `preset` | `"cyber"` | `cyber` \| `synthwave` \| `matrix` \| `amber` \| `mono` |
| `minDurationMs` | `10000` | 动画时长（界面显示 10 秒），也是收场的最早时刻。整数 0–599000 |
| `maxTimeoutMs` | `30000` | 兜底超时（界面显示 30 秒）。整数 1000–600000，且始终大于 `minDurationMs` |

- **文件里是毫秒，设置页显示秒**（1 秒 = 1000）。
- 优先级：配置文件 > `cordis.patch.yml` 的 `config` > 默认值。
- 文件缺失、损坏、字段非法 → 静默回落默认；数值越界 → 夹取到合法范围。动画照常工作。
- 动画时长不得超过兜底超时；设置页把两个字段互相收窄，越界写入会被接口拒绝（400）。

## 配色预设

| id | 观感 |
|---|---|
| `cyber`（默认） | 青 `#22e8ff` + 品红 `#ff3d9a`，近黑底，网格全开 |
| `synthwave` | 紫罗兰 `#c56bff` + 橙 `#ff9b3d`，紫黑底，网格全开 |
| `matrix` | 磷光绿，网格全开 |
| `amber` | 琥珀 / CRT 暖黄，网格全开 |
| `mono` | 跟随亮暗主题（浅色底深墨 / 深色底浅墨），关掉网格与故障效果 |

`mono` 是唯一跟随主题的一档——霓虹在浅色底上不成立，浅色环境请用它。

## 兼容性

| 项 | 值 |
|---|---|
| DSH | `0.1.6-alpha.2` \|\| `0.3.0-rc.2` \|\| `0.3.0-rc.3` \|\| `0.3.0-rc.4` \|\| `0.3.0-rc.5`（`engines.dsh` 与 `dsh.compatibility.dsh` 同值） |
| Node | `>=20` |
| 依赖 | 无 |

- 以上五个版本都在一次性 `DSH_HOME` 里走完了安装 → 启动 → 卸载，结果记在 `package.json` 的 `dsh.compatibility.dshOperations`；覆盖 npm 当前 `latest`（`0.3.0-rc.5`）及其前三个 rc。
- `0.2.x` 未验证，也未声明兼容。
- 安装器按 `engines.dsh` 校验 DSH 版本，不在范围内会直接拒绝安装（可用 `dsh plugin allow-version <包> --dsh-version <版本> --accept-risk` 显式豁免）。
- DSH 0.3 起路由认证改由 WebServer 负责（`auth`，默认 `required`，`Connection.requestRejection` 已移除）。本插件两种方式都支持：旧版走 connection 围栏，0.3 走 WebServer 准入；无 cookie 均为 401。

## 权限与风险

没有一项需要联网，也没有一项修改 DSH 源码。

| 项 | 说明 |
|---|---|
| 本地文件 | 只读写 `$DSH_HOME/dsh-splash.json`（几行 JSON）。没有其他文件访问 |
| 网络 | **零外部请求**：无遥测、无 CDN、无第三方服务 |
| HTTP 路由 | 自注册两条 exact 路由（`GET dsh-splash.config`、`POST dsh-splash.set`），仅本机、需已认证的同源页面；无 cookie 401，跨站与非 JSON 请求被拒 |
| 页面注入 | 通过官方 `webserver/index-inject` 插入 6 行（2 × `global`、`script(head)`、`style`、`html(body)`、`script(body)`） |
| 界面占用 | 开启时用 `display:none!important` 隐藏内核加载卡片；关闭、跳过或启动失败立即让位 |
| 凭据 | 不读、不写、不存任何凭据（唯一读取的环境变量是 `DSH_HOME`） |
| 依赖 | 无，不装 npm 包，不跑 install 脚本 |
| 品牌素材 | 鲸鱼 path 来自 DSH 官方 UI 资产，权利归 DeepSeek，不在本许可证覆盖内。见 [NOTICE.md](NOTICE.md) |

### 失败边界

| 状况 | 行为 |
|---|---|
| 配置缺失 / 损坏 / 字段非法 | 静默回落默认值，动画照常工作 |
| 数值越界 | 读时夹取；写接口返回 400 并说明范围 |
| 应用就绪晚于兜底超时 | 不淡出、不假装成功：切 `stuck` 态并显示「继续」按钮，露出底下的真实画面 |
| 启动失败（`Failed to load plugins`） | 立即让位并解除内核卡片隐藏 |
| 配置写入失败（磁盘 / 权限） | 设置页显示「保存失败: …」并重读状态，不静默吞掉 |
| DSH 版本不在 `engines.dsh` 内 | 安装器拒绝（需 `allow-version --accept-risk` 显式豁免） |

## 工作原理

```
内核加载卡片(BootPage) ──▶ React 挂载(BootHandoff) ──▶ 应用界面
        │  ▲                      │
        │  └─ 宿主注入行：webserver/index-inject
        └──── 客户端条目：shell.overlay（框架已渲染的第二就绪信号）
```

- **宿主半侧 `index.js`** 监听 `webserver/index-inject`，插入 6 行。其中 `script(head)` 先打开 `<html data-dsh-splash-state>`，`style` 里的 `html[data-dsh-splash-state="on"] [data-dsh-boot]{display:none!important}` 在内核卡片创建之前生效；`html(body)` 是浮层 DOM，`script(body)` 是控制器原文。
- **客户端半侧 `client.js`** 注册设置页，并往 `shell.overlay` 塞一个返回 `null` 的条目：它一挂载就说明应用框架真的渲染了。
- **持久化**：`$DSH_HOME/dsh-splash.json`，由插件自己的两条 exact 路由读写（`GET dsh-splash.config` / `POST dsh-splash.set`），写入为原子替换。

## 已知限制

- **桌面端做不到零闪烁**：Electron 先导航再启动 Host，Host 就绪前的原生加载卡片插件无法消除。Host 就绪后注入行在一个微任务内全部落地，不会与原生卡片叠影；动画从 Host 就绪后开始计时，把 `minDurationMs` 调小可更贴近真实节奏。
- **`link:` 挂载的零构建插件加载不到 `@deepseek-ai/*`**：宿主半侧只用 `node:` 内置模块，不改用官方 settings schema（`settings.register` 需要 schemastery）；鲸鱼几何作为生成数据 `fish-path.js` 随包发布。
- **控制器启动时读一次并缓存**：改 `controller.js` 需重启宿主。
- **超时不等于成功**：兜底超时到达而应用未就绪时不会假装完成，而是显示「继续」让用户查看真实画面。

## 文件

| 文件 | 职责 |
|---|---|
| `index.js` | 宿主半侧：注入行、动画 CSS、markup、配置读写、两条路由 |
| `controller.js` | 页面控制器（经典脚本，宿主读其原文注入） |
| `client.js` | 客户端半侧：设置页、i18n、帧活信号 |
| `cordis.patch.yml` | 插入本插件行（`hmr` 段默认注释） |
| `fish-path.js` | 生成物：鲸鱼 path（见 [NOTICE.md](NOTICE.md)） |
| `icon.svg` | 插件图标 |
| `NOTICE.md` / `LICENSE` | 商标与素材来源声明 / MITNC-1.1 |
| `tools/` | 零依赖的开发脚本与自测 |

## 开发

```bash
npm test                # 冒烟 + 设置页 + 控制器，不需要 DSH
npm run test:profile    # 用 DSH checkout 检查 profile 组合（找不到则跳过）
npm run preview         # 生成 preview.html：6 格实时画廊
node tools/link-profile.mjs web        # 补齐 pnpm 没建的链接
```

- CI：Ubuntu + Windows × Node 20/22 跑 `npm test`，另单跑 `node --check`（`index.js` / `controller.js` / `client.js`）。
- 热更新：`client.js` 经 hmr 轮询约 500ms 生效；`controller.js`、`index.js`、`cordis.patch.yml` 的改动需重启宿主（桌面端重启应用，Web 端重启 `dsh web` 并刷新）。`cordis.patch.yml` 的 `hmr` 段默认注释，开发时可在自己的 profile 里加 `hmr.root`。
- `tools/` 是开发脚本，不随包分发（`package.json` 的 `files` 只含运行时代码）。
- 兼容性声明改动后：`engines.dsh`、`dsh.compatibility.dsh`、`dshReleases`、`dshOperations` 四处保持一致（`npm test` 会校验）。

## 扩展

- **加配色**：`index.js` 的 `PRESETS` 加 id + 写一个 `[data-ds-preset="<id>"]` 调色板块；设置页与预览自动认新预设。可选：`client.js` 的 `preset.<id>` 文案与 `.dss-swatch[data-preset="<id>"]` 色块。
- **改日志**：`index.js` 的 `LOG_SCRIPT`（顺序数组）；落行节奏按进度里程碑，改时长会自动重排。
- **改动画**：`controller.js`（行为与计时）与 `index.js` 的 `SPLASH_CSS`（外观）。改完先 `node --check controller.js`。
- **改文案**：控制器里的 `TEXT`（中英，按 `navigator.language`）；设置页文案在 `client.js` 的 `DICTS`。

## 许可

代码采用 [MIT + No Capture License (MITNC-1.1)](LICENSE)（`SPDX-License-Identifier: LicenseRef-MITNC-1.1`），许可证原文照录自上游 [the-shop/mitnc](https://github.com/the-shop/mitnc)，仅替换版权行。

- **对非排除方照常免费**：可使用、复制、修改、合并、发布、分发、再许可与销售；`NC` 指 **No Capture**，不是 NonCommercial，商业使用与转售同样允许。
- **被排除方不获授权**：公开训练通用基础模型、却对公众限制或削弱合法科研（含预训练、架构、分词器、优化器、规模扩展）而内部模型不受此限，或把前沿模型 / 能力档位仅提供给邀请制、审批制、政府指定或独家伙伴、公众拿不到同等公开条件的实体，其关联方、代理及为其运行的爬虫 / 模型 / 服务均被排除。
- **保留全部文本与数据挖掘权利**（含欧盟 2019/790 第 4(3) 条）；再分发与衍生作品须保留完整条款，给被排除方的授权自动失效。
- **安全港与退出机制**：公开解除限制的权重、法律强制、窄范围非法内容防护、不超过 90 天的非商业预发布 / 红队窗口等不触发排除；被排除方停止触发行为并连续 30 天公开可验证后，后续权利自动恢复。完整规则以 [LICENSE](LICENSE) 为准。
- 属于 **source-available** 许可，不是 OSI 开源许可，GitHub 会显示为 `Other`；与 GPL / AGPL 等强著佐权许可不兼容。

鲸鱼标志是 DeepSeek 的资产，**不在许可覆盖范围内**，这里只作指明所装饰产品的名义使用；本插件与 DeepSeek 无隶属关系。细节与替换方法见 [NOTICE.md](NOTICE.md)。
