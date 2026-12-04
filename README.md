# 时间戳

MyPaste extension `com.mypaste.timestamp` (version `1.1.3`).

这个页面也列在 ⌘K 启动器里：输入 `>` 找到「时间戳」即可打开。

把日期、时间或 Unix 时间戳换算成多种格式：本地时间、UTC、ISO 8601、RFC 2822、Unix 秒/毫秒、星期、ISO 周与多个时区，可逐项复制。页面里直接输入或粘贴就能换算；设置 › 时间戳打开同一个页面，剪切坞里按 Ctrl+Alt+T 也会打开它并带上当前条目。内容无法识别时说明原因。在设置窗口里按 Cmd+D 把页面拆成独立窗口时，输入框里的时间会一起过去，第二个窗口直接从同一段文本重新画出全部格式。全部在本机计算，不联网。

同一个页面也是设置窗口里的时间戳菜单页（`menus[]`）：没有条目时它开在输入框上，输入或粘贴一个时间就逐行画出全部格式。菜单的 `panelShortcut`（`Ctrl+Alt+T`）是坞里的快捷键：在剪切坞聚焦、选中一条文本时按下，它打开时间戳菜单自己的窗口，并把那条记录带进去；同样的记录再次按下时抬起既有窗口。菜单里的一次复制同时记成一条新记录。

The menu's `panelShortcut` (`Ctrl+Alt+T`) is the dock chord: pressed while the clipboard dock holds focus on a text entry, it opens the timestamp menu's own window with that entry inside it, and the same entry raises the window again. The page is the surface and the menu page at once (D-1234), so the menu mount starts with an empty input and every format is painted from what the reader types or pastes; a copy made from the menu mount also becomes a record.

This repository is an independent copy extracted from the former `mypaste-code-extensions` monorepo at commit `2af6675ab1473c9e38146ea0b6da68256a293440`. It contains only this extension's tracked source files. The published `.mypaste-plugin` archives and marketplace index live in [`mypaste-extensions-catalog`](https://github.com/mypaste/mypaste-extensions-catalog).

The manifest speaks MyPaste plugin protocol v3. Installation, capability mediation, and content-digest verification are performed by the MyPaste desktop host.

## Files

- `mypaste.plugin.json`: package identity and capability declaration.
- `run.sh`, `src/`, `panel.html`, or `run`: package implementation.

## Build

```bash
bun install
bun run build
```

The generated `preview.html` is intentionally ignored; edit `src/preview.html` and `src/main.ts` instead.

## 致谢

时间换算按 POSIX 与 RFC 3339 的公开定义：https://www.rfc-editor.org/rfc/rfc3339 。本扩展没有引入第三方代码。

窗口、主题与剪贴板由 MyPaste 宿主提供：https://github.com/mypaste 。

## License

MIT. See [LICENSE](LICENSE).
