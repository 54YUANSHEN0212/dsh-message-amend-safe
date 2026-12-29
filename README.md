# dsh-message-amend-safe（安全写入版）

基于 `dsh-message-amend 0.1.7` 的界面与编辑逻辑改造（MIT，原作者 gosutry）。可以编辑会话里
用户正文、助手正文、助手思考、用户图片、压缩检查点；区别在于写盘方式和预加载缓存。

## 当前状态（2026-12-29）

- 已在 web profile 启用并运行中（`message-amend-safe`）。
- **全部会话可编辑**：配置里不再写 `allowedSessionIds`（不写即允许全部；写名单则只允许名单内会话）。
- **测试通道已移除**：`cordis.patch.yml` 中不再有 `testControlDir`，本地控制命令不再开启，Cookie 认证不能绕过。
- 旧 `dsh-message-amend` 保持禁用；原型验证插件 `dsh-session-reload-proto` 已停用。
- 备份目录保留：`$DSH_HOME/backups/dsh-message-amend-safe/`。

## 安全写入流程

1. 通过保存的 `dispose` 句柄（包装 `agents.resume` 捕获）或 `sessionController` 原始服务上下文里按标签
   `agentLoop.lifecycle(<会话id>)` 找到的清理函数，**卸载会话**（取消任务、等空闲、关 writer、从内存表移除）；
2. 等 `agents` / `sessions` 里都没有它，并确认写句柄可用；
3. 用最新磁盘日志与修改后的快照合并（修改的 seq 采用新值，磁盘新增的尾部事件保留）；
4. 用 DSH 的 `sessionFormatCatalog`（`recovery:"strict", validation:"current"`）校验整份候选日志；
5. 备份原文件；
6. 原子替换（写临时文件再改名），回读 + 再校验，失败回滚原字节；
7. 原先活着的会话经 `sessionController.resolveAgent()` 重新打开（从盘里读）。

## 预加载缓存

- **触发**：监听 `session/event`，收到 `turn/end` 后延迟 `preloadDelayMs`（默认 4000 毫秒），在后台分片读取该会话
  当前磁盘日志（读文件 → 逐事件解析 → 逐事件 DSH 严格校验），把事件快照存入缓存。分片（默认每 800 条让出一次
  事件循环）避免长时间阻塞主线程。
- **缓存命中**：`readEvents(file)` 先比对文件大小与修改时间；一致时直接返回缓存事件数组。
  于是点「编辑」时的 `/read`、`/edit` 的定位读取都走缓存。
- **保存快速路径**：`commitLog` 发现“调用方修改的正是缓存数组”，且卸载后磁盘大小/时间未变，就直接用修改后的数组
  作为整份候选——省掉“卸载后重读 30MB 日志 + 逐事件 JSON 比较”。若磁盘变了或没命中缓存，自动回退到原来的
  重读 + 逐 seq 合并路径。写前校验、编码、写盘、写后回读与严格校验始终保留。
- **5 分钟休眠**：缓存建立后，若 `preloadIdleMs`（默认 300000 毫秒＝5 分钟）内没有该会话的新 `session/event`
  或编辑动作，自动删除缓存（释放事件数组），只保留 `session/event`、`session/disposed` 监听；下一轮对话或
  新事件到来时重新唤醒并预加载。
- **上限**：最多缓存 `preloadMaxSessions`（默认 2）个会话；超出按先进先出淘汰。
- **生命周期**：`session/disposed` 与每次编辑提交开始时都会立即让该会话缓存失效；插件重新加载时清理全部定时器与缓存。
- **可关闭**：配置 `preload: false` 即回到无预加载的原路径。

## 配置（当前生效）

```yaml
- insert:
    - id: message-amend-safe
      name: dsh-message-amend-safe
      config:
        preloadDelayMs: 8000
        preloadIdleMs: 300000
        preloadMaxSessions: 2
        preloadChunk: 150
        backupKeep: 3
```

可选：`preload: false`、`preloadChunk`、`allowedSessionIds: [...]`（收紧写入范围）。

## 性能与开销（离线基准，30.9MB、89,978 条事件的修复备份）

| 步骤 | 耗时 |
|---|---|
| 读文件 + 解析全部事件 | 2.2 秒 |
| 逐事件比较合并 | 1.6 秒 |
| 写前 DSH 严格校验 | 2.5 秒 |
| 编码（JSON 序列化 + zstd） | 1.9 秒 |
| 写后回读解析 | 3.2 秒 |
| 写后 DSH 严格校验 | 2.1 秒 |
| **合计** | **约 13.6 秒**，独立进程峰值内存约 1.8GB |

`/edit` 进入 `commitLog` 前还有一次全量读取定位（约 2.2 秒），点编辑时 `/read` 也读一次（约 2.2 秒）。
预加载命中后，这几段（读取、定位、卸载后重读、全量比较）被省掉，**保存预计约 9–10 秒**（小/中会话预计 1–2 秒）；
点「编辑」可立即打开原文。写前/写后严格校验 + 编码 + 回读仍占约 9–10 秒，这是保留完整校验的代价；
若要进一步降到 1–3 秒，需要改成“只重压被改动事件所在的帧 + 结构等价性校验”，风险更高，尚未实现。

每轮结束后（30MB 会话）后台预加载会消耗约 4–5 秒分片 CPU 与一份约 0.4GB 的堆快照（RSS 峰值约 1.8GB）；
5 分钟无活动后释放。若觉得每轮开销大，可把 `preload: false` 或调大 `preloadDelayMs`。

## 尚未验证 / 限制

- 图片替换、压缩检查点/摘要在新 `commitLog` 下未逐项实测（代码沿用原插件逻辑，走同一写盘流程）。
- 会话正在生成时拒绝编辑、两次并发编辑、DSH 重启后的持久化未实测；写前/写后均通过官方严格校验，且每次都有备份可回滚。
- 依赖 DSH 内部结构：`Symbol.for("cordis.original")`、`fiber._disposables`、effect 标签 `agentLoop.lifecycle(<id>)`、
  对 `agents.resume` 原型的包装。DSH 升级后若这些变化，卸载/快速路径会报错并中止写入（fail-closed），需要适配。
- 预加载的 `turn/end` 自动触发的完整链路（事件监听 → 延迟 → 切片预读）已按 DSH 现有事件实现，手动调用验证过缓存/快速路径/休眠；
  首轮实际触发会在下一次回答结束后自然发生，尚未在本报告写作时观测到结果。

## 备份与恢复

- 每次写入前先备份原文件到 `$DSH_HOME/backups/dsh-message-amend-safe/<会话id>-<时间>.zstd`：
  顺序是“候选日志通过 DSH 严格校验 → 备份旧文件 → 覆盖 → 回读/校验，失败则回滚到旧字节”。
- **滚动保留**：每个会话默认只保留最近 `backupKeep: 3` 份备份，超出自动删最旧的（可在 config 调 1–100）。
  例如 30MB 会话最多约占 3×30MB 备份空间。
- 回滚：先停用本插件（或确保该会话不在内存），把备份拷回 `<DSH_HOME>/sessions/<项目目录>/<会话id>/session.v4.jsonl.zstd`，
  再刷新页面打开。
- 不建议同时启用旧的 `dsh-message-amend`（仍为 `disabled: true`）。
