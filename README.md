# dsh-recent-sessions

DSH Web GUI 客户端插件：在侧栏**工作区浏览器上方**显示「最近使用」会话列表，点击直接切回该会话。

## 效果

- **宽栏**：36px 小节头「最近使用 / Recent」+ 初始 N 行（标题、工作区名、相对时间，如「2小时」、行尾的定位按钮），样式沿用原生工作区浏览器的 36px 节头 / 32px 行 / 原生 token（`--dsw-alias-*`），与下方「工作区」节头对齐。N 由配置项决定，默认 5。
- **列表底部展开按钮**：还有会话未显示时，列表下方显示一个图标按钮（向下箭头）；每次点击再显示 5 个，仍有隐藏会话时按钮继续显示，全部显示后隐藏。展开数量只保存在当前页面的组件状态里，刷新后恢复为配置的初始数量。
- **时间与定位按钮**：桌面端（支持悬浮的设备）默认隐藏行尾的相对时间和准星定位按钮，鼠标悬浮该行或用键盘聚焦时再显示；等待交互的紧凑状态文案（「待审批」等）始终可见。触屏等无悬浮设备保持常显。
- **定位按钮**：点击宽栏行尾的准星按钮不会切换主视图，而是像选择搜索结果一样在侧栏工作区浏览器里展开该会话所属的工作区（树状分组时连同祖先工作区），按需点「显示更多」越过行数水位，然后平滑滚动到该会话并短暂描边高亮（系统开启「减少动态效果」时改为即时滚动）。当前处于「仅显示已归档」筛选而目标会话被隐藏时无法定位。
- **定时任务触发的会话也计入最近使用**：DSH 原生会话列表只把来源为「用户」的消息算进 `updatedAt`，定时提醒消息来源是 `schedule`，所以不会自动刷新会话时间。插件额外通过现有 `schedule.catalog()` 只读查询读取各定时任务最近一次已送达回执（`lastDelivery.deliveredAt`），把目标会话的最近活动时间合并进排序和「×分钟前」显示；并跟随 `schedule/changed` 事件即时刷新。没有 `schedule/catalog` 权限、没有定时任务或旧版 Host 不支持回执时，自动退回原生 `updatedAt` 行为。
- **窄栏（rail）**：N 个圆形头像 chip（标题首字），点击同样打开会话；当前会话 chip 有描边高亮。窄栏同样支持上述展开按钮。
- 状态标记复用原生 `StateDot` 组件（与下方工作区会话行同一组件）：运行中 = 旋转 spinner，等待审批/回答/计划待审 = 警示色圆点，子智能体运行中 = spinner，完成未读 = 成功色圆点，空闲 = 不显示（与原生行一致）；等待交互时行尾显示紧凑文案（「待审批」等）代替相对时间。
- 当前主视图会话整行高亮。
- 时间标签复用原生 `@deepseek-ai/dsh-client-ui-primitives` 的 `relativeTime`（zh「刚刚/5分钟/…」、en「now/5min/…」），30 秒刷新。
- 无符合条件的会话时整节自动隐藏。

## 配置

在 **设置 → 插件 → dsh-recent-sessions → 配置** 中调整两项，改完立即生效（写入 profile 的 Cordis patch，无需重启）：

| 选项 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| 初始显示条数 / Sessions shown initially | 数字 1–50 | `5` | 侧栏初始列出多少个最近会话；列表底部按钮会在此基础上每次再显示 5 个 |
| 包含子会话 / Include subagent sessions | 开关 | 关 | 开启后子智能体创建的会话也会进入列表 |

两项都是 Host 侧 `Config` 的 `volatile` 字段：`lib/index.js` 导出 schema，`lib/client.js` 通过 `ctx.configForms` 读取已接受的值并订阅变化。

## 行为与复用

- 数据来源：`useSessions`（`byId` 投影，排除 blank/已归档，子代理默认排除（可开关打开），按 `updatedAt` 降序排列，初始显示 N 条，N 来自配置，展开状态由组件内 `visibleCount` 临时保存）+ `useWorkspaces`（工作区名匹配 `cwd`）+ `useSessionStatus`（状态 map，与原生行同一判定路径）+ 可选 `schedule.catalog()`（只读：每会话取 `max(session.updatedAt, 最近一次定时送达的 deliveredAt)`；展开按钮只在还有隐藏会话时渲染，不写入任何持久化存储）。
- 定时任务只有在任务仍在 Host 目录中且带有 `lastDelivery` 时才能从目录取回时间；删除任务后该会话会退回原生 `updatedAt`。这是 DSH 当前把 `schedule` 来源排除在 `sessionListMetadata.lastPromptAt` 之外的客户端补足方案，长期根治可在 DSH 原生列表元数据中把定时送达纳入时间。
- 打开会话走**现有** `uiWorkspace.openSession(id)` 通道（与原生浏览器会话行的点击路径相同），不新增任何协议/服务。
- 定位按钮不调用新的宿主能力：它直接驱动原生工作区浏览器已有的控件（工作区行展开、`overflow:` 的「显示更多」按钮），再对会话行调用与原生搜索定位相同的 `scrollIntoView({ block: "nearest" })`，并给目标行加一次性的 `data-dsh-recent-sessions-target` 高亮属性（1.6 秒后移除）。行键（`workspace:` / `session:` / `overflow:`）、`data-row-key` 与 `aria-expanded` 是当前 DSH 原生浏览器的 DOM 契约。
- 列表通过 portal 渲染到 `regionArea`（`[data-slot="sidebar.workspaces"]` 出口的同级 flex 列）内、浏览器出口之前；宿主节点由 MutationObserver 跟随浏览器重挂载自动归位；插件卸载时宿主节点移除，不留 DOM。
- 入口注册在 `sidebar.footer.action`（list 槽，安全，不挤占 single 槽的浏览器本体）。
- 只读 + 导航：无文件读写、不新增协议/服务；除可选的 `schedule.catalog()` 只读查询和现有 `schedule/changed` 订阅外不发请求。

## 安装

任意 DSH（Web GUI）→ **插件 → 添加插件**，三选一：

1. **GitHub 仓库地址**（推荐）：

   ```
   git+https://github.com/myml/dsh-recent-sessions.git
   ```

2. **npm 包名**：`dsh-recent-sessions`（如已发布）；界面内可切换中国大陆镜像源。
3. **本地目录路径**：指向本仓库 checkout。

安装器会自动将包加入 profile 的 `dsh.profile.bundles`，下次启动（或 live patchReload）生效。

## 版本兼容

清单声明 `engines.dsh: >=0.2.1-rc.2`。插件依赖该版本的原生内部实现（`sidebar.workspaces` 插槽、根 hook、`StateDot`/`relativeTime`/`Switch` 导出、`plugins.row.config` 槽、`configForms` 服务、`--dsw-` CSS 变量，以及工作区浏览器的 `data-row-key` 行键、工作区行的 `aria-expanded` 和「显示更多」按钮）；DSH 大版本更新后若内部变化，需升级本包并重新安装（DSH 会按 engines 在安装前明确拒绝不兼容组合）。

## 文件

- `package.json` — 清单：`dsh.bundle.patch`（boot graph 补丁）、`dsh.client.platform=web`，`immediately: true`，`inject` 声明加载顺序依赖。
- `cordis.patch.yml` — boot graph 插入项（`- insert:` 形式，顶层 `id`）。
- `lib/index.js` — host 端加载入口：导出 `Config`（`limit` / `showSubagents`，均为 `volatile`），`apply` 为空。
- `lib/client.js` — 浏览器 IIFE bundle（`window.__ModuleLoader__.load`），导出对象形式 `{ apply, inject: ["slots","locale","configForms"] }`；同时注册侧栏列表（`sidebar.footer.action`）与插件配置页（`plugins.row.config`，键为 `dsh-recent-sessions#recent-sessions`）。
- 样式以 `<style data-plugin="dsh-recent-sessions">` 注入，全部按 `[data-dsh-recent-sessions]` 作用域隔离。

## 卸载

```bash
dsh plugin --profile web remove dsh-recent-sessions
```

或 设置 → 插件 中移除。
