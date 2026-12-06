# Implementation excerpts

These excerpts come from the macOS Grok Desktop customization described on the [project page](../README.md). Each excerpt uses helpers from the full application.

## Serialize TextEdit operations

An Apple event can time out while TextEdit is still waiting on a dialog. The dispatch handler acquires a shared lock before it talks to TextEdit. If a call times out, the handler records the TextEdit process and tells the user how to recover. Later calls surface the same recovery step while that process is running. The handler releases its lock when it exits.

From `Resources/mac-tools.mjs` in my local client.

```javascript
export async function callTool(name, args) {
  if (!name.startsWith('textedit_')) return executeTool(name, args);
  const release = await lockTextEdit();
  try {
    const blocked = await fs.readFile(blockedPath, 'utf8').then(JSON.parse).catch(() => null);
    if (blocked?.pid && alive(blocked.pid)) {
      throw new Error('文本编辑的上一次操作超时，应用可能仍在等待保存或权限提示。请先处理提示并重开文本编辑；不要继续保存、修改工具程序或改用外部写入同一文稿。');
    }
    if (blocked) await fs.unlink(blockedPath).catch(() => {});
    try { return await executeTool(name, args); }
    catch (error) {
      if (error.killed || error.code === 'ETIMEDOUT') {
        const pid = await textEditPID();
        await fs.writeFile(blockedPath, JSON.stringify({pid, time: new Date().toISOString()}), {mode: 0o600});
        throw new Error('文本编辑操作已等待30秒，已停止后续文本编辑操作以防保存请求互相卡住。请处理文本编辑的提示并重开文本编辑，再继续任务。');
      }
      throw error;
    }
  } finally { await release(); }
}
```

Before reporting a successful save, the backing operation reads the saved UTF-8 content from disk and compares it with the requested text.

## Restore a Grok Build session

The Agent Client Protocol sends saved updates after `session/load`. Applying them on top of an existing in-memory copy can show the same messages twice. The client drains pending updates, keeps the current snapshot, and clears the display before loading. If the request fails, it restores the previous snapshot. After a successful load, the replayed updates provide the display state.

Adapted from `Sources/GrokDesktopCore/ACPClient.swift` in [Grok Desktop v0.1.36](https://github.com/wolfqing/GrokDesktop/tree/v0.1.36) by wolfqing. My changes add the pre-load snapshot reset and restore the prior snapshot on failure. The excerpt includes upstream code licensed under [Apache License 2.0](../licenses/GrokDesktop-Apache-2.0.txt). Copyright 2026 wolfqing for the upstream portion.

```swift
private func ensureAgentLoaded(_ workspace: SessionWorkspace) async throws {
    if workspace.loadedOnAgent { return }
    try await connectIfNeeded()
    flushSessionUpdates()
    let previous = workspace.snapshot()
    // ACP replays the saved conversation. Replace the cached view before replay.
    workspace.adopt(SessionSnapshot())
    do {
        _ = try await request(
            method: "session/load",
            params: [
                "sessionId": workspace.id,
                "cwd": reportedSessionCWD(localPath: workspace.cwd.path),
                "mcpServers": []
            ]
        )
        flushSessionUpdates()
    } catch {
        workspace.adopt(previous)
        throw error
    }
    workspace.loadedOnAgent = true
    workspace.mode = mode
    rememberLoaded(workspace.id)
    workspace.lastError = nil
}
```
