# 提交到 dsh-plugin.org

它**不是网页表单**。收录流程是纯 GitHub 的：公开仓库 → 加 topic `dsh-plugin` → 按模板开 Issue，然后等它扫。

来源：<https://dsh-plugin.org/zh/submit>

## 现在的状态

| 收录要求 | 状态 |
|---|---|
| 公开仓库 | ✅ <https://github.com/zfwoo/dsh-splash>（CI 两次全绿） |
| GitHub topic `dsh-plugin` | ❌ **还没加** |
| 仓库描述（About） | ❌ **还没填** |
| README 含安装命令 `dsh plugin --profile web add <包名>` | ✅ `github:zfwoo/dsh-splash` |
| 导出 `apply(ctx)` | ✅ `index.js` 与 `client.js` 各一处 |
| 仓库根有 `package.json`（包名 + 版本） | ✅ `@local/dsh-splash` 1.0.0 |
| 开源许可证 | ✅ MITNC-1.1（source-available） |
| 截图 / 演示 | ✅ `docs/screenshot.png` |
| 能力分类 | 界面与体验 |
| npm 包（**只**决定是否进 DSH 内「插件中心」） | ❌ 未发布；`@local/*` 这个 scope 在 npm 上发不出去 |

还剩两件手工操作（topic + 描述）和一件提交动作（把 `zfwoo` 的替换推上去），然后开 Issue。

## 剩下的三步

**1. 把仓库地址推上去**（本地已把占位用户名全部换成了 `zfwoo`）

```bash
cd D:/MyWork/DeepseekHarness/work/local-plugins/dsh-splash
npm test
git add -A
git commit -m "docs: point repository metadata and install command at zfwoo/dsh-splash"
git push
```

**2. 加 topic 与描述**：仓库页右侧 About 的齿轮 → Topics 填 `dsh-plugin` → Description 填

```
DeepSeek Harness 的赛博朋克启动画面：React 挂载前铺满屏幕，进度计与启动日志共用一条时间轴，任意键跳过，自带独立设置页。零依赖、零构建。
```

**3. 开 Issue**：<https://github.com/dshplugin/dsh-plugin-hub/issues/new>，标题与正文见下。

## Issue 标题

```
[插件提交] zfwoo/dsh-splash — 给 DSH 换上一段 10 秒赛博朋克启动画面
```

## Issue 正文

```markdown
### 仓库地址
https://github.com/zfwoo/dsh-splash

### 一句话价值
给 DeepSeek Harness 换上一段 10 秒赛博朋克启动画面：在 React 挂载前就铺满屏幕（透视网格、CRT 扫描线、霓虹鲸鱼、逐行启动日志），进度计与日志共用同一条时间轴，任意键或点击即跳过，并自带一个与「通用设置」同级的设置页。

### 能力分类
界面与体验

### 安装命令
dsh plugin --profile web add github:zfwoo/dsh-splash

### 兼容与运行要求
- DSH：开发与验证于 0.1.6-alpha.2（alpha 期，插件 API 会变；仓库 README 的「兼容性」一节列了它依仗的三个契约）
- 平台：Electron 桌面应用 与 dsh web 都验证过
- Node ≥ 20
- 依赖：无；无构建步骤；不跑 install 脚本
- 桌面端 profile 由 Electron 独占，需要直接编辑 profile 的 dependencies 与 dsh.profile.bundles（README 有步骤）

### 许可证
MIT + No Capture License (MITNC-1.1)，source-available（非 OSI 开源）；见 LICENSE。

### 截图 / 演示
仓库图标见 icon.svg。运行 `npm run preview` 会在本地生成 6 格实时预览画廊（全部配色预设，跑的是真实注入表与真实控制器）。

### 补充说明
权限与外部服务：零外部网络请求，无遥测、无 CDN；只读写 $DSH_HOME/dsh-splash.json 一个小 JSON；自注册两条本机 exact 路由（GET dsh-splash.config / POST dsh-splash.set），走 DSH 的 connection 围栏（无 cookie 401、跨站拒绝）；用官方 webserver/index-inject 注入 6 行，未修改任何 DSH 源码。

已知限制：开启时以 CSS 隐藏内核加载卡片，关闭/跳过/启动失败都会立即让位；鲸鱼标志来自 DSH 官方 UI 资产，权利归 DeepSeek、不在本许可证覆盖内（见 NOTICE.md），非官方项目、与 DeepSeek 无隶属关系。

### 提交前自查
- [x] 仓库已公开
- [x] 已添加 GitHub topic：dsh-plugin
- [x] README 包含安装命令
- [x] 插件导出 apply(ctx) 模块
- [x] 仓库根目录包含 package.json
```

## 收录之后

把徽章加进 README 顶部（`your-owner` / `your-plugin-slug` 用详情页地址里的值替换）：

```markdown
[![Listed on dsh-plugin.org](https://dsh-plugin.org/badges/listed.svg)](https://dsh-plugin.org/plugins/zfwoo/dsh-splash)
```

## 想进 DSH 内的「插件中心」就得发 npm

市场照常收录没有 npm 包的仓库，用户按上面的 `github:` 命令源码安装；但**插件中心只列能用 NPM 一键装的**。要进插件中心：

1. 把包名改成你真实拥有的 scope（例如 `@你的用户名/dsh-splash`）。`@local` 是本地约定，npm 上不存在，发不出去。
2. 改名只需三处镜像：`package.json` 的 `name`、`client.js` 的模块 `id`、`cordis.patch.yml` 的 `name`。冒烟测试会告诉你漏了哪个。
3. `npm publish --access public`，然后重新 `tools/link-profile.mjs` 一次。
