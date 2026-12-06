# UnlockTest v26.1206.1

## 🇨🇳 中文更新日志

### 安全加固：写接口跨站防护

- `POST /api/plugin/unlock-test/probe` 现要求 `Content-Type: application/json`，否则返回 `415`；浏览器跨站表单或 `text/plain` 请求无法再触发或取消探测。
- 请求头 `Sec-Fetch-Site` 标记为跨站（`cross-site`）或同站子域（`same-site`）时返回 `403`。
- 管理员身份校验仍最先执行，访客请求一律 `403`。插件自带的解锁矩阵与悬浮小组件本就发送 JSON，使用不受影响。

### 安全加固：访客快照白名单投影

- 访客读取的节点数据改为按白名单字段构建，并将取值统一转换为字符串、数字或布尔值。
- 修复访客可见每个节点 `taskId` 与 `lastAttemptAt` 的问题；原始输出、IPv4/IPv6 地址及今后新增的内部字段默认不会暴露给访客。
- 节点名称、分组与地区始终取自 Komari 节点列表，不使用快照中的旧值。管理员视图保持不变。

### 安全加固：浮窗渲染

- `escapeHTML` 不再把 `0` 和 `false` 转成空字符串，诊断弹窗中退出码 `0` 现可正常显示。
- 运行时长、完成数等计数在写入 HTML 前统一转为非负整数。
- 移除内联 `onclick` 与 `window.kmUl*` 全局函数，改为事件委托，仅接受固定的操作名称。

### 回归测试

- 新增恶意输入测试，将 `"><img src=x onerror=…>` 送入探测接口、访客快照、转义函数、解析器与 Logo 回退以及浮窗浏览器渲染，断言不产生任何原始标签或 `on*` 属性；以上测试在修复前的代码上会失败。

### 验证

- 全部 38 项单元测试、浮窗与矩阵浏览器测试通过；项目内 JavaScript 原生语法检查与 `git diff --check` 通过。
- 本地测试包版本：`26.1206.1`。
- SHA-256：`aea82c2df33afb7a949cf711d38fafecb7b4faec237bb797beac3487473db69c`。

## 🇬🇧 English Changelog

### Security: Cross-Site Protection for Writes

- `POST /api/plugin/unlock-test/probe` now requires `Content-Type: application/json` and returns `415` otherwise, so cross-site form or `text/plain` posts can no longer trigger or cancel probes.
- Requests whose `Sec-Fetch-Site` header is `cross-site` or `same-site` (a sibling subdomain) are rejected with `403`.
- The administrator check still runs first and guests always get `403`. The bundled matrix page and widget already send JSON, so they are unaffected.

### Security: Allow-Listed Guest Snapshot

- Node data served to guests is now built from an allow-list of fields, with values coerced to strings, numbers or booleans.
- Fixes guests seeing each node's `taskId` and `lastAttemptAt`. Raw output, IPv4/IPv6 addresses and any internal field added later stay hidden from guests by default.
- Node names, groups and regions always come from the Komari node list, never from stale snapshot values. The administrator view is unchanged.

### Security: Widget Rendering

- `escapeHTML` no longer turns `0` and `false` into empty strings, so an exit code of `0` now shows in the diagnostic modal.
- Counters such as elapsed time and finished count are coerced to non-negative integers before reaching HTML.
- Inline `onclick` handlers and the `window.kmUl*` globals are replaced by a delegated listener that accepts only a fixed set of action names.

### Regression Tests

- New hostile-input tests feed `"><img src=x onerror=…>` through the probe route, the guest snapshot, the escape helpers, the parser and logo fallback, and the widget in a browser, asserting that no raw markup or `on*` attribute is produced. These tests fail on the code before this release.

### Validation

- All 38 unit tests plus the widget and matrix browser tests pass; JavaScript syntax checks and `git diff --check` passed.
- Local test package version: `26.1206.1`.
- SHA-256: `aea82c2df33afb7a949cf711d38fafecb7b4faec237bb797beac3487473db69c`.
