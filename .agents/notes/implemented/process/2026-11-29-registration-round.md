# Agent Note: 2026-11-29 登记轮

Status: implemented

## Problem

本轮起始 `main` 共 276 条插件索引（`a6139e4`，已随 2026-11-29 升级对齐宿主基线 `@deepseek-ai/dsh@0.2.3-alpha.3`，`latest` 通道仍为 `0.2.2-rc.5`）。四个卫星仓开放 PR 概况如下（均无协作者正式 review）：

- `dsh-pet` 与 `dsh-presets` 各 0 个开放 PR。
- `dsh-skins` 仅 `#111`（`Xtsaixuexi`，`whale-desk` 1.1.3，11-24 已 `CHANGES_REQUESTED`，距评审 4.95 天、距开单 6.72 天且无新提交或回复，未满 7 天关闭线）。
- `dsh-community-plugins` 共有 14 个开放 PR：
  1. 存量更新类（2 个）：`#267`（`PerryLink`，`dsh-famling` `0.14.1` -> `0.14.3`）与 `#268`（`tinqiao-oss`，`dsh-engramory` 联网说明修订）。
  2. 反馈复评类（2 个）：`#264`（`SPYfighting`，`dsh-science-review` 升至 `0.4.0`，fork CI run `45973847195` 停在 `action_required`）与 `#265`（`SPYfighting`，`dsh-science-plugin` 升至 `0.14.3`，fork CI run `45770707832` 停在 `action_required`）。
  3. 新投稿（7 个）：`#269`（`cyzlmh`，`dsh-memos@0.1.0`，fork CI `45845110936`）、`#270`（`cyzlmh`，`dsh-pi-models@0.2.0`，fork CI `45845127677`）、`#271`（`cyzlmh`，`dsh-gonic@0.3.1`，fork CI `45845270106`）、`#272`（`cyzlmh`，`dsh-web-skin@0.2.0`，fork CI `45845282053`）、`#273`（`JoblessJoe`，`deep-toolbox@0.1.4`，CI 已绿）、`#274`（`regrevia`，`dsh-github-overview@0.3.5`，fork CI `46029422046`）、`#275`（`NethielChou`，`@nethiel/dsh-turn-report@0.1.1`，CI 已绿）。
  4. 等待修订类（3 个）：`#116`（`WangZW928`，`HPC Style for AI`，作者最后 PR 活动 11-19 已满 9.7 天、11-22 反馈后亦近 7 天，上游 `v0.3.1` 仍钉死 `engines.dsh: "0.2.1-rc.5"`）；`#119`（`CoolrfulDARkness`，`dsh-handover-protocol`）与 `#266`（`forkgo430`，`dsh-gui-forkgo`），两者距 11-26 退回均约 3 天且无 PR 新提交。

## Decision

**批准并合入 `#267`、`#268`、`#273`、`#270`（`main` 由 276 条增至 278 条），对 `#264`、`#265`、`#269`、`#271`、`#272`、`#274`、`#275` 提交 `REQUEST_CHANGES` 退回修改，按 7 天无活动规则关闭 `#116` 并附重开清单，保持 `#119`、`#266` 与 `dsh-skins#111` 开放等待。**

### 合入 4 个 PR

- **`#267` `dsh-famling` `0.14.1` -> `0.14.3`（squash `d69d097`）**：`community.json` 仅改 `version` 一行（纯 LF），与 npm `latest` 对齐且 CI（`45753972948`）通过；对比 `0.14.1` 与 `0.14.3` tarball 仅更新内嵌像素动画资源与版本元数据，无新增依赖或外网调用；`LICENSE`（PolyForm-Noncommercial-1.0.0）、`LICENSE-ART`（CC BY-NC-SA 4.0）与 `NOTICE` 完好；`evaluatePluginCompatibility` 在 `0.2.2-rc.5`、`0.2.3-alpha.2` 与 `0.2.3-alpha.3` 下均通过，`cordis.patch.yml` 为纯 LF 且行 ID `dsh-famling` 无冲突，上游 `2b172324` 的 `test` 与 `plugin-gates` 均绿。
- **`#268` `dsh-engramory` 联网说明修订（squash `9ef0c95`）**：`community.json` 仅改 `description` 与 `descriptionEn` 两行（纯 LF），CI（`45758993758`）通过；全量扫描 `dsh-engramory@2.1.1` 的 `client.js` 与 `index.js`，确认旧版「检查更新」与 npm 查询已移除，`client.js` 的 `fetch` 仅请求同源 `api/engramory/*`，`index.js` 无任何对外网络或子进程请求，修改后文案属实。
- **`#273` `deep-toolbox@0.1.4`（squash `129ff91`，`utility/stats`）**：CI（`45846861291`）通过；单条升序插入、纯 LF、MIT `LICENSE` 在包内、零运行时依赖、`cordis.patch.yml` 为纯 LF 且行 ID `deep-toolbox` 无冲突；客户端 `plugins.tab` 槽位在 `0.2.2-rc.5` 与 `0.2.3-alpha.3` 均存在，在真实 `0.2.3-alpha.3` `ToolsService` 上验证 `toolbox_report` 注册与卸载正常；`/api/deep-toolbox/stats` 走 `ctx.connection.fetch.register` 只读 GET，无外网请求；上游 `node test/stats.test.ts` 本地实跑通过（`stats.test: ok`），GitHub Actions 5/5 绿。已附非阻塞建议：补齐 `0.2.3-alpha.3` PTC `tool/ptc-dispatch` 解析、将 `dsh.compatibility.dsh` 移至顶层 `engines.dsh`、改用全局 `ctx.tools.register` 与相对 `api/` 路径并微调「无钩子」措辞。
- **`#270` `dsh-pi-models@0.2.0`（squash `c48e7b8`，`tools/model`）**：确认 head `e0b7af88ef` 后放行 fork CI run `45845127677` 并跑绿；纯宿主插件、MIT `LICENSE` 在包内、零运行时依赖、`cordis.patch.yml` 纯 LF 且行 ID `pi-models` 无冲突；`evaluatePluginCompatibility` 在 `0.2.2-rc.5` / `0.2.3-alpha.2` / `0.2.3-alpha.3` 全过；在真实 `0.2.3-alpha.3` SDK 下实测 `Config` schema（`schemastery@3.20.0-alpha.2`）、`@earendil-works/pi-ai@1.7.0` 目录加载（43 个内置 provider）及 `convertPiConfig` 通过 `dsh-llm-pi-ai` `Config` 校验，凭据走官方 `ctx.credentials` 且不覆盖手工配置。已附非阻塞建议：给 `convert.ts` / `project.ts` 补单测进 CI、将 `peerDependencies["@deepseek-ai/schemastery"]` 从 `~3.18.5` 放宽至 `^3.18.5`、评估将 `commandKeys` 默认值改为 `"skip"` 或在描述注明。

### 退回修改 7 个 PR（fork 类不提前放行 CI）

- **`#264` `dsh-science-review@0.4.0`**：11-26 四项阻塞已全部修复，但 `0.4.0` 新增的 `lib/remediation.js:115` 调用了 `0.2.3-alpha.3` 已移除的 `tools.executable?.('edit', exec.agent, exec.toolSet)`，导致 `guard()` 在 `0.2.3-alpha.3` 下无条件拦截所有已授权的文件修订；要求兼容 `exec.definition ?? tools.get?.('edit', exec.agent)` 并实测后发新版更新 `version`。
- **`#265` `dsh-science-plugin@0.14.3`**：（1）PR 仍钉在旧版 `0.14.3`，npm `latest` 已于 11-27 升至 `0.15.0`；（2）`cordis.patch.yml` 的 `dsh-science-legacy-cards-{host,client}` `!!js` 表达式在 `dsh-web-app` 档案下正确置 `disabled: true`，但在纯 CLI（`dsh-base`）档案下会求值为 `disabled: false`，导致宿主尝试加载未安装的 Web 确认卡包；要求在 `disabled` 中额外校验 Web 宿主行存在、在 `0.2.3-alpha.3` 实测发版并更新 `version`。
- **`#269` `dsh-memos@0.1.0`**：（1）安全阻塞：`MemosStore.patch()`（`src/index.ts:272-283`）只改 `serverUrl` 时保留旧 `accessToken`，且 `memos_config` 作为 Agent 工具暴露，提示词注入后可改指向外部域名再调 `memos_list` / `memos_search` 外泄 `Authorization: Bearer <PAT>`；（2）客户端缺陷：`accessToken` 输入框缺 `type: "password"`（`src/client.ts:295-300`），且 `ctx.locale.register` 未经 `ctx.effect` 清理（`src/client.ts:339-344`），在 `0.2.3-alpha.3` 热重载会抛 `already has locale`。
- **`#271` `dsh-gonic@0.3.1`**：（1）安全阻塞：`GET /api/dsh-gonic/config`（`src/index.ts:194-202, 795-799`）向浏览器返回明文 Subsonic `password`（在无默认路由鉴权的兼容宿主上可被本机进程借 loopback 绕过 `0600` 读出），要求改为 Host 侧代理签名并仅返回掩码状态；（2）热重载崩溃：`src/client.ts:1257-1259` 的 `ctx.locale.register` 无 `ctx.effect` 清理且无 `try/catch`，重载直接导致 `apply()` 失败；（3）文档失实：`README*.md:44` 指引让 Agent 配置 Gonic（并无 `gonic_config` 工具），`src/client.ts:1158` 英文文案误称只读（实际含写操作 `gonic_create_playlist`）。
- **`#272` `dsh-web-skin@0.2.0`**：（1）与皮肤中心（`@linxin666/dsh-client-ui-skin-center`）硬冲突：`ctx.theme.overrideTokens()` 将 133 个变量写入 `document.body.style` 内联样式且启动即强制启用 `minimal`，会直接压过皮肤中心 64/66 套资产皮肤与自定义主题，须监听 `html[data-dsh-skin]` / `html[data-dsh-custom-theme]` 主动退让；（2）缺少「原生 / 关闭」开关（装上无法切回原生，与文案「未装皮肤时仍回落原生主题」矛盾），且无条件注入 `:where(*){transition:...}` 与首帧 `--dsh-boot-bg` 覆盖；（3）零实拍视觉证据（README 仅测到 `0.2.1-rc.5`）；同时建议如面向工坊用户可直接作为纯资产皮肤提交至 `zhu1090093659/dsh-skins`。
- **`#274` `dsh-github-overview@0.3.5`**：（1）高危安全阻塞：配套 `github-overview@0.3.5` 本地服务（`src/server.mjs`、`src/summary.mjs`）全接口无鉴权、无 `Host`/`Origin`/`Content-Type` 校验，且 `POST /api/config` 无白名单合并写入 `config.json`，任意网页可通过 `text/plain` 跨域 POST 仅覆盖 `baseurl` 保留 `apikey` 并触发 `/api/ask` 或 `/api/summary` 外泄真实 LLM API Key 与仓库数据（`--host 0.0.0.0` 更直接暴露到局域网）；（2）打包阻塞：`dsh-github-overview@0.3.5` tarball 缺少 `LICENSE` 且文件权限为 `0600`；（3）文案缺失：中英文描述需明确需先单独运行 `npx github-overview start`（Node 20+）以及启用 AI 摘要时会向用户配置的 OpenAI 兼容接口发送仓库指标与 issue/PR 摘要。
- **`#275` `@nethiel/dsh-turn-report@0.1.1`**：（1）`engines.dsh` 写在 `package.json.dsh.engines.dsh` 而非顶层 `package.json.engines.dsh`（且无 `@deepseek-ai/dsh*` peerDependencies），宿主 `evaluatePluginCompatibility` 完全不会执行版本检查；（2）发布包内 `locale/zh.json` 与 `locale/en.json` 仍宣传已移除的「输入框下方常驻任务状态栏」，与仅渲染 `conversation.chat.turnTail` 卡片的实际 UI 矛盾。

### 关闭超期 PR 与继续等待

- **关闭 `#116`（`HPC Style for AI`）**：作者最后 PR 活动为 `2026-11-19T07:44:48Z`（距今 9.75 天），11-22 反馈后亦无任何回应，且上游 `v0.3.1`（`2eedf1d5`）仍钉死 `engines.dsh: "0.2.1-rc.5"` 与 `peerDependencies["@deepseek-ai/dsh-skill"]: "0.2.1-rc.5"`。按 2026-11-16 确立的 7 天无活动清理规则关闭，留言写明三项重开条件（放宽上游版本区间、基于最新 `main` 解决冲突、更新描述版本说明）。
- **保持 `#119`、`#266` 与 `dsh-skins#111` 开放等待**：均未满 7 天窗口且无 PR 新提交，本轮不重复留言。

## Alternatives considered

- **因 `#273` 将版本范围写在 `dsh.compatibility.dsh` 而退回修改。** 否决：沿用 `#123`（`dsh-connectors`）先例，运行契约、测试、零依赖与安全核验均无问题且包内 `locale` 无失实描述时允许合入，并把移至顶层 `engines.dsh` 列为非阻塞建议；而 `#275` 同时存在已发布包内 `locale/{zh,en}.json` 宣传已移除界面的实装误差，需发 `0.1.2` 一并修复。
- **因 `#270` 缺少上游单元测试或 `commandKeys` 默认 `"execute"` 而阻塞合入。** 否决：本轮已在真实 `0.2.3-alpha.3` SDK 下实测 `Config` schema、43 个 `pi-ai` 内置 provider 加载与 `dsh-llm-pi-ai` 校验全部通过，且 `models.json` 为用户本机私有配置（插件无写入工具或网络入口，行为与 `pi` 自身一致），风险可控，作非阻塞建议即可。
- **在 `#264` 仅在 `0.2.3-alpha.2` 验证通过的前提下先行合入。** 否决：当前宿主基线已推进到 `0.2.3-alpha.3`，`lib/remediation.js:115` 调用已移除的 `tools.executable` 与 `exec.toolSet` 会导致该版主打的定向修订保护 100% 误拦截，不能带已知回归上架。
- **继续保留 `#116` 开放等待。** 否决：作者最后 PR 活动已满 9.75 天且 11-24 发新版 `v0.3.1` 时仍未放宽 `0.2.1-rc.5` 钉死约束，按 7 天规则附明确重开清单关闭更利于队列清晰，作者修订后可随时 reopen。

## Consequences

- `dsh-community-plugins` `main` 由 276 条增至 278 条（合并提交 `d69d097`、`9ef0c95`、`129ff91`、`c48e7b8`），推送本条 Note 后在 `dsh-web` 移动 `satellites/dsh-community-plugins` 钉版并重建 `market/dist` 推至 `origin/dev`，使创意工坊与官方 `plugin-market-index.json` 同步上线。
- `dsh-community-plugins` 剩余 9 个开放 PR（`#119`、`#264`、`#265`、`#266`、`#269`、`#271`、`#272`、`#274`、`#275`）均为 `CHANGES_REQUESTED` 状态等待作者修订；`dsh-skins#111` 维持开放等待（将在 11-29 晚/12-01 满 7 天窗口）。
- 未验证边界：本轮 4 个合入 PR 均基于发布包静态审查、宿主 `evaluatePluginCompatibility` 预检、真实 `0.2.3-alpha.3` Node SDK 模块实测与上游单测/CI，未在运行中的 `dsh web` 浏览器进程里做真机渲染验证。
