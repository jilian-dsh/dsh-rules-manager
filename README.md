# dsh-rules-manager（规则、命令与技能管理）

![license](https://img.shields.io/github/license/jilian-dsh/dsh-rules-manager)
![version](https://img.shields.io/badge/version-1.7.1-blue)
![node](https://img.shields.io/badge/node-%3E%3D22-green)
![topic](https://img.shields.io/badge/topic-dsh--plugin-blue)
![lang](https://img.shields.io/badge/lang-中文%20%7C%20English-lightgrey)

> DeepSeek Harness（DSH）的规则、命令与技能管理插件：**/rules 斜杠命令** + 设置页**「规则、命令与技能」面板**（可视化编辑规则、查看命令清单、**自定义你自己的命令**（支持禁用/启用）、**管理技能**（查看/禁用/启用/删除进回收站）、**备份与一键恢复**）。
>
> ⚡ 规则保存在 `$DSH_HOME/AGENTS.md`，任何修改**实时生效**（DSH 自动热加载），每次修改前**自动备份**，可随时**一键恢复到任意备份时刻**。
>
> 当前版本 **1.7.1**（适配 DSH `0.3.0-rc.5`：兼容范围放宽至 `<0.4.0-0`，统计 GET 接口显式声明匿名可读，无业务数据变更）。1.7.0 起单包双面合并：设置面板 client 并入本包，新增 `dsh.client` 与 `exports["./client"]`；装本包即含设置页，不再需要 `dsh-rules-manager-client`。此前版本含技能使用统计、使用徽章与核心保护、CRLF 解析修复、0.2.2 适配。

## ✨ 功能

| 能力 | 入口 | 说明 |
|---|---|---|
| 列出 / 查看 / 新增 / 修改 / 删除 / **禁用 / 恢复**规则 | `/rules` 命令 或 设置→规则、命令与技能 | 规则 = 用户全局规则（AGENTS.md），按分区组织，全文可视化编辑 |
| 命令清单 | 设置→规则、命令与技能 →「命令」 | 只读展示所有可用斜杠命令（名称/说明/用法） |
| **自定义命令** | 设置→规则、命令与技能 →「自定义命令」 | 你自己定义快捷指令：在聊天框输入 `/名字`，把预设内容发送给 AI 执行；**支持带参数**（见下）；**支持禁用/启用**（禁用后斜杠命令停用、内容保留、随时恢复）；预设内容较长时默认收起，点「详情」展开 |
| **技能管理** | 设置→规则、命令与技能 →「技能」 | 查看已安装技能（名称+简介+全文）、**禁用**（移出技能目录，内容原样保留）、**启用**（原样搬回）、**删除**（移入回收站 `~/.dsh/.backups/trash-<时间戳>/`，随时可恢复）；禁用/删除需重启 DSH 后完全生效 |
| **备份与恢复** | 设置→规则、命令与技能 →「备份与恢复」 | 查看所有自动备份（时间 / 规则条数 / 大小），一键恢复到某个备份时刻；打开本页时自动把超出的旧备份移入回收站（保留最近 5 份） |
| **技能使用统计与上下文注入** | 设置→规则、命令与技能 →「技能」（卡片徽章）＋ `GET /api/rules-manager/skill-usage` | 本插件记录各技能的使用次数：徽章显示「用过 N 次」；对话开始前按需附带「技能名 → 实际文件路径」（默认最多 25 条、正文 ≤4000 字符、每 agent 仅一次） |

### 使用示例

```
/rules                    列出全部规则
/rules show 2             查看规则 2 全文
/rules add 我的规则｜这是正文  新增规则（｜ 分隔标题和正文，全角半角均可）
/rules edit 2 新正文       修改规则 2 正文
/rules delete 3           删除规则 3（编号不复用）
/rules health             规则体检：统计条数/分区/自由区域，检查缺等级/空正文/长正文/重复标题
```

自定义命令：设置页定义 `hello` = "请热情地欢迎我"，聊天框输入 `/hello` 即可触发。

### 技能使用统计与上下文注入

- **数据**：本插件自行采集并存储各技能的使用统计（能力学习自 [`dsh-skill-scoreboard`](https://github.com/EIGHTfs/dsh-skill-scoreboard)，MIT）。
- **两种计数**：`count`＝按会话去重（同一会话同一技能只计 1 次）；`loads`＝每次成功加载都计。
- **采集方式**：`skill` 工具调用、或 `read` 直接读取技能文件，均计一次；同一次调用按 `callId` 去重。
- **注入开关**：`injectEnabled`，默认**开**。
- **条数上限**：`injectTopN`，默认 **25**。
- **字符上限**：`injectMaxChars`，默认 **4000**；超限逐行截断，末行提示「（其余 N 个 skill 已省略）」。
- **频次与空数据**：注入挂在 `agent/pre-step`，**每个 agent 仅注入一次**；无数据时不注入。
- **接口**：`GET /api/rules-manager/skill-usage` 返回 `{ ok, skills: [{ name, count, loads, lastUsedAt }], total, totalLoads }`。

### ⚖️ 执行等级（新用户必读）

每条规则的标题末尾写着**执行等级**，例如 `### [规则 9] PS 编码与命令执行（执行等级：A+D）`。它决定规则被**机器强制执行**的程度：

| 等级 | 含义 | 机器行为 |
|---|---|---|
| **A** | 硬拦 | 违反规则的工具调用被**直接拒绝**（模型无法自行绕过） |
| **B** | 纠察 | 检测到违规文本时**审计留痕 + 注入提醒** |
| **C** | 时序 | 按事件顺序判定，违规**拒绝**（如先授权后操作） |
| **D** | 自证 | 需要你（或 AI）**自证说明**，不硬拦 |
| **M** | 元规则 | 管规则本身的规则 |

- 等级可组合（如 `A+D` = 硬拦 + 自证）。
- **新增规则时，如果标题没写执行等级**，会自动补 `（执行等级：D）` 并提示——D 级只是自证提示、**不会硬拦**。想要硬拦效果，请在标题里写 `（执行等级：A）`（可带其他等级组合）。
- 规则引擎（dsh-rule-engine）只对标题带等级、且等级含 A/C/M 的规则做工具层硬拦；B/D 级做文本纠察与自证提示。

### 自定义命令带参数（迭代③）

命令名后面可以跟**参数**，参数会拼进预设内容再发给 AI。规则 3 条：

1. **预设内容里写了 `{input}`** → 参数整体替换到每个 `{input}` 位置（可多处使用）；**该命令不带参数时会提示用法，不发送残缺内容**；
2. **没写 `{input}` 且有参数** → 参数自动追加到预设内容末尾（换行分隔）；
3. **没写 `{input}` 且不带参数** → 只发预设内容本身（和之前行为完全一致，老命令不受影响）。

```
预设：请用一句话总结：{input}
输入：/summarize 本周工作进展
发送：请用一句话总结：本周工作进展

预设：请生成周报
输入：/weekly-report 本月收入 5 万
发送：请生成周报
     本月收入 5 万        ← 参数自动追加到末尾

预设：请热情地欢迎我
输入：/hello             ← 不带参数
发送：请热情地欢迎我
```

## 🕊️ 自由区域（Free Zone）支持（1.4.3）

AGENTS.md 支持一个**自由区域**：被 `<!-- free-zone:start -->` / `<!-- free-zone:end -->` 注释标记框住的区段。**模型可读、正常生效，但规则引擎（dsh-rule-engine）不解析、不强制**（不硬拦、不审计、不进 /guard rules）——适合放"想生效但不想被机器强制"的软约束、第三方守则（如法律工作守则）等。

- **区内条目格式**：`### [规则 F<n>]`（F = Free 前缀，如 `F1`、`F2`），禁止使用主编号 `### [规则 N]`；
- **管理**：自由区域条目在 `/rules list` 与设置页「规则」中以独立「自由区域」分组展示，**可编辑 / 禁用 / 删除**（与普通规则操作一致）；
- **新增普通规则**：`/rules add` 自动插入到 `free-zone:start` **之前**，不会掉进自由区；
- **新增自由规则**：需手动在 `free-zone:start/end` 标记内写 `### [规则 F2]` 格式；
- **转正**：把 F 编号改为主编号并移出本区，规则引擎自动接管强制执行；
- **命令支持**：`/rules show F1`、`/rules edit F1 新正文`、`/rules delete F1`（1.4.3 起支持字母编号）。

### 📝 新增一条自由规则（零基础三步）

`/rules add` **不能**把规则加进自由区域（这是刻意设计，防止普通规则掉进"引擎不强制"的区域）。请按下面三步操作：

1. 若装有 dsh-rule-engine：先在聊天框输入 **`/guard unlock`**（AGENTS.md 受写保护，unlock 默认放行 10 分钟，钥匙只在用户手里）；
2. 用记事本打开 `$DSH_HOME/AGENTS.md`（`$DSH_HOME` 即你的 DSH 数据目录，Windows 默认 `%USERPROFILE%\.dsh`），拉到文件**末尾**，找到 `<!-- free-zone:start -->` 和 `<!-- free-zone:end -->` 两行标记，在**两行之间**按下面格式粘贴（编号从 F2 开始顺延，F1 已被示例占用，不能与已有编号重复）：

   ```markdown
   ### [规则 F2] 你的守则标题
   守则正文内容（想写多行就多写几行）。
   ```

3. 保存文件——**立即生效，无需重启**。也可以直接让 AI 助手帮你写（同样先 `/guard unlock`）。

> 注意：**不要**把内容写在 free-zone 标记之外，否则会被规则引擎按普通规则解析（不带执行等级则不会硬拦，但会进 /guard rules 清单）。

## 🛡️ 安全设计

- **自动备份**：每次修改 AGENTS.md 前，完整备份到 `$DSH_HOME/.backups/AGENTS.md-<时间戳>.bak`，时间戳含毫秒，同一秒内连续操作也不会互相覆盖；
- **保留最近 5 份（移入回收站）**：自动保留最近 5 份备份；超出部分**移入回收站**（`.backups/trash-<时间戳>/`，可恢复，不永久删除）。打开「备份与恢复」页时也会自动执行一次超额清理；
- **一键恢复（双保险）**：恢复备份时，先把当前 AGENTS.md **再自动备份一份**再写回——恢复错了也能随时退回，永远不会丢数据；
- **删除不改编号**：删除规则后其余编号不变，避免引用错乱；
- **命令名冲突防护**：自定义命令与系统命令（/rules、/compact 等）同名会被拒绝；
- **命令名规范**：只能小写字母、数字、连字符或下划线（`/^[a-z][a-z0-9_-]*$/`）；
- **参数拼装**：预设内容里的 `{input}` 占位符会被命令后输入的内容替换（可多处使用）；没写 `{input}` 时参数自动追加到预设末尾（换行分隔）；含 `{input}` 的命令不带参数会提示用法（不发送残缺内容），不含 `{input}` 的命令不带参数则只发预设内容（兼容旧行为）。
- **技能管理防乱序**：技能以目录名为唯一标识，无编号无分区——禁用=整目录移走、启用=原样搬回、删除=整目录进回收站，不存在"插回排序"逻辑，天然不会乱序；启用时目标已存在会被拒绝（绝不覆盖）；技能名仅限字母/数字/连字符/下划线（防路径穿越）。
- **命令禁用防乱序**：禁用/启用只改 `commands.json` 条目上的 `disabled` 字段，不搬移、不改列表顺序。

## 🔐 权限、依赖、外部服务与失败边界（DSH STORE 披露）

> 面向插件商城（DSH STORE）自动审核与安装者；普通用户可跳过。
> 声明原则：只陈述实际能力，不因申请自动上架而省略或弱化。

- **文件访问**：读写 `$DSH_HOME/AGENTS.md`（规则文件）与 `$DSH_HOME/commands.json`、`$DSH_HOME/disabled-rules.json`（自定义命令与禁用状态）；技能管理对 `$DSH_HOME/skills/` 下的技能目录做重命名/移动（禁用=移出、启用=移回、删除=移入 `.backups/trash-<时间戳>/`，可恢复）；规则修改前自动备份到 `$DSH_HOME/.backups/AGENTS.md-<时间戳>.bak`。与规则引擎联动展示时只读 `rule-engine-tools.json` / `rule-engine.log.jsonl`（服务面板）。
- **网络**：**无**。本插件不发起任何网络请求。
- **命令执行**：**无**。本插件不执行系统命令或子进程；"命令"指 DSH 生态的斜杠命令（如 `/rules`）数据操作。
- **凭据**：**无**。不读取环境变量、API Key、令牌等凭据。
- **依赖**：单包安装，设置面板随包加载（client 已并入本包，`dsh.client` ＋ `exports["./client"]`）；peer 依赖 `@deepseek-ai/cordis`、`@deepseek-ai/dsh-home-paths`、`@deepseek-ai/dsh-typert-protocol`、`@deepseek-ai/dsh-llm`（DSH 官方运行时接口）。`package.json` 无安装期生命周期脚本（无 preinstall/install/postinstall/prepare）。
- **外部服务**：无。
- **失败边界**：规则修改**先备份后写入**，写失败保持原文件；技能移动采用"整目录改名"，目标已存在时**拒绝**（绝不覆盖）；恢复备份前会把当前文件再备份一次（双保险）；所有操作失败均不静默——详见上文「🛡️ 安全设计」与下文「⚠️ 已知问题与踩坑」。
- **权限等级**（保守自评）：**高**（可写用户规则/命令/技能数据并移动技能目录）——建议安装前阅读「安全设计」章节并按需二次审查。
- **发行固定源**：见文末「发行固定源」章节（唯一真相源，由发布脚本自动维护）。

## ⚠️ 已知问题与踩坑

- **使用次数只统计本插件开始采集之后的调用**：更早的历史来自一次性迁移，不会随旧记录继续增长。
- **数据保存在插件自己的数据文件里**：徽章与接口只反映这份数据；换设备或清空数据目录后从头计。
- **上下文注入只做一次**：注入发生在每个 agent 第一次装载时，后续轮次不会重复。

## 📦 安装

### 方式一：bundle 一键安装（推荐，标准 DSH 插件）

`dsh-rules-manager` 是符合官方规范的 **bundle 包**（package.json 声明 `dsh.bundle`，包内自带 `cordis.patch.yml`），可通过官方插件命令一键安装：

```sh
dsh plugin --profile web add dsh-rules-manager
```

dsh 会自动：安装本包（单包，设置面板随包加载）、把本包追加进该 profile 的 `dsh.profile.bundles`、加载包内 `cordis.patch.yml` 挂载 host 命令与 Remote 服务（客户端由 `dsh.client` 发现）。重启 DSH 后设置页出现「规则、命令与技能」，聊天框可用 `/rules`。

卸载：

```sh
dsh plugin --profile web remove dsh-rules-manager
```

> 本 bundle 同时满足插件市场（如 DSH Creative Workshop 类目录）的 `dsh.bundle.patch` 结构验证收录条件。

### 方式二：npm 安装 + 手动装配（自动管理依赖，保持原装配方式）

本插件发布在 npm，包名 `dsh-rules-manager`（**单包**：host ＋ 设置面板 client）：

```sh
# 在 $DSH_HOME/profiles/web 目录下安装（或你配置的插件目录）
npm install dsh-rules-manager
```

然后在 `$DSH_HOME/profiles/web/cordis.patch.yml` 装配（见下方「DSH 插件装配三步」第 2 步，host 引用改成 npm 包名），重启 DSH 即可。

> 注：npm 包与下方「拷贝」方式内容一致，二选一即可；DSH 依赖（`@deepseek-ai/*`）会自动按 peerDependencies 解析。

### 方式三：源码拷贝（DSH 插件装配三步）

本仓库包含两个包，都需要装配：

1. **拷贝**：把 `dsh-rules-manager/` 放到 `$DSH_HOME/profiles/web/` 下；
2. **装配**：在 `$DSH_HOME/profiles/web/cordis.patch.yml` 追加：

   ```yaml
   - insert:
       - id: rules-manager
         name: './rules-manager/index.js'
       - id: rules-manager-service
         name: './rules-manager/service.js'
       - id: rules-manager-client
   ```

3. **重启** DSH（Electron 窗口 ✕ → 重新打开）。设置页出现「规则、命令与技能」，聊天框可用 `/rules`。

> 说明：client 包必须放在 `profiles/node_modules/`（DSH 的 client 插件发现机制按 npm 包名解析）；依赖通过 `profiles/node_modules` 的 junction 森林解析 DSH 自带包。

## 🏗️ 架构

```
dsh-rules-manager/              host 插件（纯 Node，无需构建）
├── index.js                    /rules 斜杠命令（聊天框管理规则）
├── service.js                  Remote 服务（TypertRemoteService，供设置面板调用）
├── rules-core.js               共享核心：AGENTS.md 解析 / 备份 / 增删改
├── index.js                    host 面占位入口
└── client.js                   设置页「规则、命令与技能」面板（手写 __ModuleLoader__ bundle）
```

- host 端定位 home 用 `@deepseek-ai/dsh-home-paths` 的 `resolveDshHome()`；
- client→host 通过 Typert Remote：`ctx.remote.$mount({package, descriptors})` + `ctx.get("remote.rulesManager")`；
- 自定义命令执行时用 `invocation.agent.followup(message)` 把预设内容投递给 AI（官方投递通道）。

## 🧪 开发与测试

```sh
node test-service.js   # 101 项断言：Remote 标记 + 规则 CRUD + 用户命令（含参数）+ 备份恢复（隔离环境）
node test-local.js     # 33 项断言：/rules 命令全场景（含规则体检，隔离环境）
```

两个测试都用**临时 DSH_HOME + AGENTS.md 副本**，不触碰真实文件。

## 版本历史

| 版本 | 日期 | 要点 |
|---|---|---|
| **1.7.1** | 2026-12-26 | DSH 0.3 适配：`engines.dsh` 与 DSH peer 上界放宽至 `<0.4.0-0`（`dshCompat.max` 同步为 `0.4.0-0`）；`GET /api/rules-manager/skill-usage` 显式 `auth: "anonymous"`，保留 DSH 0.2.2-rc.2 之后的匿名只读语义；无业务逻辑与数据格式变更 |
| **1.7.0** | 2026-11-07 | 单包双面合并：设置面板 client 并入本包（`dsh.client`＋`exports["./client"]`）；装本包即含设置页，旧 `dsh-rules-manager-client` 废弃；本包从 `projects\oss` monorepo 拆为独立仓 |
| **1.6.1** | 2026-11-06 | 0.2.2 适配：服务端无设置页/导航引用，未改码；本版仅版本号变更 |
| **1.6.0** | 2026-09-14 | 技能列表过滤无 `SKILL.md` 的目录；新增技能使用次数统计（记分板口径，`dsh-skill-scoreboard`）与核心资产保护机制——**是否保护由技能自声明**（其 `SKILL.md` frontmatter 写 `protected: true`），面板可标记/取消；修复 CRLF 换行技能描述解析（影响 9 个技能） |
| **1.5.4** | 2026-09-07 | 规则 / 命令 / 技能三面板稳定版；技能管理支持查看、禁用/启用、删除进回收站 |

> 另：合并上游 PR #1／#2（2026-10-06）带来两处行为修复——typert codec 改用 `create()` 写法、`AGENTS.md` 缺失时启动兜底。
> 更早版本见 git 提交历史。

## 发行固定源

- **1.6.0** 固定于 main Commit `1a8ff53`（`git checkout 1a8ff53` 可复现 npm `dsh-rules-manager@1.6.0` 与 GitHub Release v1.6.0 同源代码）。

> **1.5.4** 固定于 main 分支的发布提交（`git checkout <hash>` 可复现 npm `dsh-rules-manager@1.5.4` 与 GitHub Release v1.5.4 同源代码）。**发布 commit 由发布脚本在三通道完成后自动回填。**

## 🙏 致谢

- 技能使用统计能力学习自 [dsh-skill-scoreboard](https://github.com/EIGHTfs/dsh-skill-scoreboard)：作者 **EIGHTfs**，**MIT** 许可。
- 感谢 **FoolishWiser** 对规则与命令管理的贡献（PR #1、PR #2，2026-10-06 合入）。

## 📄 许可证

[MIT](LICENSE)。版权 (c) 2026 dsh-rules-manager contributors。

---

*本项目为社区插件，与 DeepSeek Harness 官方仓库相互独立。发现方式：GitHub 话题 `dsh-plugin`。*

## 🔁 从旧版迁移（1.7.0 起单包）

若你此前装过 `dsh-rules-manager-client`，按三步迁移：

1. **删旧依赖**：从 profile 依赖里移除 `dsh-rules-manager-client`；
2. **装新包**：`dsh plugin --profile <你的profile> add dsh-rules-manager`（1.7.0 已含设置面板，无需另装 client）；
3. **重启 DSH**：设置页「规则、命令与技能」随主包加载。
