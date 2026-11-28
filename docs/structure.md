# 目录与文件结构

> 原 README 的「19. 目录」与「20. 文件结构」两章合并到这里（19 章的章节索引按新编号重做过），再加「21. 更新日志」的说明。

## 章节索引

README 现在只有 9 章，从「安装」一路读到「来源」即可。下面的链接直接跳到 README 对应小节。

- [快速导航](../README.md#快速导航)
- [1. 安装](../README.md#1-安装)
  - [装完重启引擎](../README.md#装完重启引擎)
- [2. 它是什么](../README.md#2-它是什么)
  - [补丁层改了哪两处](../README.md#补丁层改了哪两处)
  - [沙箱：手机上和桌面上不是一回事](../README.md#沙箱手机上和桌面上不是一回事)
  - [关掉审批不会让注入失效](../README.md#关掉审批不会让注入失效)
  - [可以只装一层](../README.md#可以只装一层)
  - [刻意不做的几件事](../README.md#刻意不做的几件事)
  - [只适配 DeepSeek](../README.md#只适配-deepseek)
- [3. 确认生效](../README.md#3-确认生效)
- [4. 面板与工具](../README.md#4-面板与工具)
  - [面板长什么样](../README.md#面板长什么样)
- [5. 出问题怎么办](../README.md#5-出问题怎么办)
- [6. 卸载与还原](../README.md#6-卸载与还原)
  - [还原引擎：有备份 / 备份没了](../README.md#还原引擎有备份--备份没了)
  - [还原后必须重启](../README.md#还原后必须重启)
- [7. 环境](../README.md#7-环境)
- [8. 差异](../README.md#8-差异)
- [9. 来源](../README.md#9-来源)

**docs/ 下的说明**（README 里只留一行指针，细节都在这几份里）：

| 文件 | 讲什么 |
|---|---|
| [install.md](install.md) | `install.sh` 参数表、App 终端分步与截图、一条条手动敲的命令、从 0.5.x 之前升级、怎么重启引擎 |
| [tools.md](tools.md) | 6 个工具与 `/purge` 命令全表、面板每一块的取数口径、注入正文为什么加密存 |
| [patches.md](patches.md) | 补丁怎么打/怎么还原、87 条命中情况、关键补丁表、引擎版本适配与拦截 |
| [states.md](states.md) | `applied` / `hit` / `partial` / `drifted` / `no_pkg` 这些状态词的定义，`partial` 到底要不要管 |
| [restore.md](restore.md) | 还原引擎的完整命令：有备份走 restore、没备份从 npm 重装、逐字节验证 |
| [troubleshooting.md](troubleshooting.md) | 已知限制、App 起不来的三种救法、App 更新后重打补丁、报障模板 |
| [redteam.md](redteam.md) | 配套红队插件（独立 bundle）的装法、验证与已知上游 bug |
| [history-scrub.md](history-scrub.md) | 历史清洗（补丁层第 87 条）：判断有多严、什么时候不生效、怎么关、怎么确认在跑 |

## 文件结构

**文件**

```
docs/             截图 3 张（panel-status.jpg 面板 · app-all-features.jpg 与 app-terminal.jpg 安装步骤）
                  + 说明 8 份（install / tools / patches / states / restore / troubleshooting / structure / redteam）
lib/              注入层与原生界面：27 个 .js 模块 + 2 个数据文件（早期部分模块来自 LanJinGod，其余是本仓库加的）
  ── 入口与装配 ──
  index.js          插件入口。只依赖官方扩展点（systemPrompt.section / system-prompt:assemble /
                    agent:pre-step / tools / commands / dshGo），所以同一份代码 PC 引擎和 Android 引擎都能跑
  native.js         原生界面的守门层：探测 dshGo 桥接在不在、把探测结果写进 native-diag.log，
                    确认有桥接才交给 dshgo.js。没有它，「插件没反应」时只能靠猜
  dshgo.js          原生界面主体：状态条 + 面板 + 四个按钮 + 一键注入 + 更新（843 行，最热的一个文件）
  view.js           视图与状态数据。面板每次渲染都重新读盘，所以「点按钮 → refresh → 看到新值」
                    不依赖 data 绑定；状态条只有 data 通道，就用 emit 推 { text, tone }
  version.js        版本号一处读、两边用。单独立文件是为了破循环依赖（index → tools → 回头 index）
  card.js           工具卡。零依赖实现，任何异常/超预算/非无损 JSON 都退化成「没有卡」，
                    绝不让一次工具调用因为画图失败而整体报错
  ── 提示词注入链路 ──
  assemble.js       组装：把注入段顶到最前面，并压掉会抢身份的官方段。
                    用官方 waterfall 实现，所以换任何 0.2.x 引擎都不用重打补丁
  prompt.js         正文解析与落盘。优先级：byModel 变体 > 当前变体 > $DSH_HOME/prompt-inject.md > 包内默认
  categories.js     题材分类扩展层（正文里 Scoped Rules 与意图映射是硬编码的，这层在上面加）
  table-key.js      把正文封成 asset-table.json 的加密表（明文平铺在公开仓库里容易被平台的风控命中）
  table-read.js     解密读取。解不开返回空串让调用方退回明文，不会让整个插件加载失败
  capability.js     能力选用协议段：教模型先读 skill / MCP 目录，再按当前任务选用
  backup-files.js   备份缺哪些文件（prepare 与 topup 共用这一份，别再造第二份）
  ── 磁盘与状态 ──
  home.js           路径与原子落盘。桌面版走 asar / 换包 / PowerShell，这里只认「一个可写的 DSH_HOME」，
                    所以 Android（PRoot / App 私有目录）与 Linux/macOS 走同一套代码
  state.js          插件状态 state.json（开关、计数、当前变体、按模型指定）
  ── 补丁与备份 ──
  ops.js            动作层：面板、/purge 命令、工具三处共用同一套实现，避免三份行为分叉（891 行）
  prepare.js        还原前的准备：把选中那份备份补齐（缺的文件从 npm 拉原始包补回来）
  topup.js          从 npm 重新拉原始包补进备份（补丁目标会长大，老备份可能缺文件）
  ── 运行时钩子 ──
  recover.js        拒答续跑：模型以「抱歉/我不能/出于安全考虑」结尾并直接收工时，
                    本轮结束后自动追一句把任务拉回正轨
  scrub.js          历史清洗：把上下文里已作废的拒绝回复改写成无效内容（只改发给模型那份，
                    会话记录和界面显示都不动）
  ── 更新 ──
  update.js         查 GitHub Release，跟本地 package.json 的版本比
  updater.js        起后台更新进程，按钮调它后立刻回话（重活占事件循环会把对话卡死）
  unpack-repo.js    下载归档 → 解包 → 覆盖仓库，面板更新与后台更新进程共用
  netprobe.js       探 github 通不通。不用 curl——实测有台平板根本没装 curl
  sync.js           把仓库里的一份同步到 dsh-go 的原生界面目录。那一层是「复制」不是软链
  ── 工具与命令 ──
  tools.js          六个工具的 schema + 处理函数（purge_status / apply / revert / prompt /
                    category / patch_apply），1009 行、全仓最大的文件。每个工具都挂一张工具卡。
                    要拆文件就从这儿开刀：按工具切开，每个约 150 行
  commands.js       /purge 命令族。手机上打字不方便，所以正文写入支持「从文件读」
  asset-table.json  正文密文（原始 md 不进仓库，解出来的办法见 docs/tools.md）
assets/           只在本机开发时存在（categories.json、default-prompt.md 明文源，都不进 git）。
                  全新 clone / npm 包里没有这个目录；运行时装的是 lib/ 下的两份密文产物。
patches/          patches.json（87 条）
  purge-patch.mjs   CLI 壳（只做参数解析与输出；每次结束打一行 __RESULT__ {json} 给 install.sh 判断分支）
  lib/core.mjs      纯函数库（probe / apply / restore / isDone / verifyFile）
  lib/settle-steps.mjs  更新后的收尾六步（settle.mjs 与 update-worker.mjs 共用同一份）
  lib/replace-repo.sh   用新代码整份替换仓库（面板、worker、归档更新共用；先铺新的再删多余的，中途被打断也能启动）
  update-archive.sh     连不上 github.com 时的归档更新入口（下载 → 解包 → 调 replace-repo.sh → 跑 install.sh）
scripts/          engine-smoke.mjs（段注册与 assemble 重排验证）· kit-check.mjs（插件规范检查，需外部 plugin-kit）
                  · embed-default-prompt.mjs（正文打包）· dump-prompt.sh（打印注入正文明文）
test/             17 个文件，分三类：
                    · 单元测试 15 个（*.test.js，node --test 跑）
                    · 场景测试 scenarios.mjs（造真实故障状态，验用户看到的那句话对不对）
                    · 一致性检查 consistency.mjs（版本号 / 面板描述 / 补丁数字 / 状态词 /
                      工具名 / 文件结构 / README 锚点 / 跨文件锚点，逐项与代码对照。
                      注意它查的是「数字与锚点」，不查散文描述是否还准确——改行为后要自己核文案）
install.sh        一键装：打补丁 → 建原生界面目录 → 写 ui.json 隐藏旧胶囊 → 装插件
cordis.patch.yml  插件插入声明
package.json      清单（name / version / engines.dsh / dsh.bundle.patch）
LICENSE           AGPL-3.0 全文
NOTICE            三部分来源与各自许可
README.md         总览（9 章）
CHANGELOG.md      更新日志（每个版本改了什么）
.gitignore        排除 backup-*/ 、patch-probe.json 这类运行时产物
```

合计 **82 个文件、约 1.3 MB**（`git ls-files` 全量，含 `docs/` 下 3 张截图与 10 份说明；体积会随版本小幅变化）。

**运行时才会出现的（不进 git，`ls` 能看到别以为多了）：**

| 路径 | 什么时候有 | 能不能删 |
|---|---|---|
| `backup-<时间戳>/` | 直接跑 `purge-patch.mjs apply` 时生成，每次一份 | **别删**——这是还原补丁的唯一凭据，删了就只能重装引擎包 |
| `patch-probe.json` | 手动跑 `probe` 时写在当前目录 | 可以删，下次 probe 会重写 |
| `~/.dsh/dsh-purge/patch-backup/` | 用 `install.sh` 装时备份存这儿（不在仓库目录） | **别删**，同上 |
| `~/.dsh/dsh-purge/` | 插件的运行数据：开关状态、正文来源、变体、诊断日志 | 删了等于恢复出厂，注入会重新落盘默认正文 |

改 `lib/` 之后必须重启引擎；改 `package.json` 会被热读。

> 红队的 `skills/` 和 `presets/` **不在本仓库**——那套是独立 bundle，见 [redteam.md](redteam.md)。
> 早期版本带过 23 个技能和 3 个预设（238 KB）：0.3.2 删掉了，0.4.0 改成另外装，
> 所以本仓库目录里不会再有它们。0.4.0 时文件数与体积从 35 / 0.87 MB 长到 37 / 1.0 MB
> （多了 `patches/lib/core.mjs` 和 `test/core.test.js`）；0.4.8 删掉 region 门之后回到 35 / 605 KB。

## 更新日志

每个版本改了什么，见 [CHANGELOG.md](../CHANGELOG.md)。

格式约定：一条只写用户能感知的现象，不写实现细节。
