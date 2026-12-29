# Installing fly-star.edt-mcp 1.2.0

Put the plugin into 1C:EDT, sign in, and connect an AI client. Every step can be checked by eye; at the end there is a ready prompt with which an AI installs the plugin itself.

## What you need

- 1C:EDT version 2026.1, 2026.2 or 2027.1. The same archive installs on all three.
- No separate Java: it comes inside EDT.
- The file `fly-star.edt-mcp-1.2.0.zip` from the releases page `https://github.com/FlyStarOne/1c-edt-mcp/releases`: it downloads with no GitHub account and no key. Do not unpack it.
- Internet and a Google account: needed for sign-in and the licence check.
- An AI client that speaks MCP over HTTP: Claude Code, Cursor, VS Code with Copilot, Cline, Antigravity and similar.

## Installing the archive by hand

If the plugin is already installed, update it through the plugin update window and restart EDT: no key is needed. The steps below are for a first installation from the archive.

Save your work in EDT first. Then follow the steps. Item names are given as an English EDT shows them, the Russian ones in brackets.

1. In the top menu open Help («Справка») → Install New Software... («Установить новое ПО...»).
2. Next to the Work with: («Работать с:») field press Add... («Добавить...»). The Add Repository («Добавить репозиторий») window opens.
3. In that window press Archive... («Архив...») and choose the file `fly-star.edt-mcp-1.2.0.zip`. Type any name in the Name field, for example `fly-star`. Press Add («Добавить»).
4. The list shows the category `fly-star.edt-mcp`. Tick it or the item `fly-star.edt-mcp (1C AI tools for EDT)` inside it. If the list is empty, clear Group items by category («Группировать элементы по категории»).
5. Press Next («Далее»). On the Install Details page press Next again, then Finish («Готово»).
6. The plugin is not signed, so on a first installation EDT asks about unsigned content (a window with the word Unsigned). Confirm the installation.
7. When EDT offers to restart, press Restart Now («Перезапустить»).

Check: after the restart the top menu bar of EDT has an item `fly-star.edt-mcp`. If it is not there, the plugin did not install: go back to step 4 and look at what you ticked.

## First start and sign-in

The plugin server starts together with EDT by itself (that is the default), and the plugin window opens at start too.

### Signing in with Google

1. In the top menu choose `fly-star.edt-mcp` → "Sign in with Google".
2. A browser opens. Choose your Google account and confirm.
3. The sign-in window in EDT closes by itself, there is no code to type. If the browser did not open by itself, the window shows an address and a code: open the address by hand and enter the code.

A new account gets 200 gift calls: every call of a plugin tool spends one. The licence term and the call history show in the plugin window (menu `fly-star.edt-mcp` → "Open the fly-star.edt-mcp window"). While you are not signed in, and also when the gift and the subscription have run out, only two tools answer: `get_skill` and `self_status`.

### The status icon

The status bar at the bottom of the EDT window carries the Fly Star icon. Green: the server listens and the licence is active. Red: the server is stopped, failed to start or is still starting; it also stays red while the licence is not active. The port is written beside it, and hovering the mouse shows a detailed status.

### Settings and the client address

Window («Окно») → Preferences («Параметры») → `fly-star.edt-mcp`, the General («Общие») tab. It has the field "MCP port:", the box "Start the server when EDT opens", the buttons Start, Stop, Restart and the line "Client address: ..." with a copy button. Take the address from that line: if the default port is busy, it will be different.

EDT must be open with a project open in it: otherwise the AI sees nothing. With several EDT windows the client needs just one address: a call for a project that is open in another window is handed to that window by the server.

## The server address and a check

The default address is `http://localhost:12250/mcp`, Streamable HTTP. The server listens on this computer only. No token and no headers are needed.

To check that the server answers, in PowerShell:

```
curl.exe http://localhost:12250/health
```

An answer like `{"status":"ok","edt_version":"...","phase":"ready"}` means the server works and the project is loaded. If `phase` is not `ready`, wait: EDT is still indexing the project.

## Connecting an AI client

Pick your client and do only its block. The server name is `fly-star-edt-mcp` everywhere. If your port is not 12250, change it in the address. Restart the client after the setup.

### Claude Code

One command in a terminal:

```
claude mcp add --transport http --scope user fly-star-edt-mcp http://localhost:12250/mcp
```

Check: `claude mcp list` shows `fly-star-edt-mcp` as connected.

### Cursor

The file `.cursor/mcp.json` in the project root:

```
{
  "mcpServers": {
    "fly-star-edt-mcp": {
      "url": "http://localhost:12250/mcp"
    }
  }
}
```

> Do not write `"type": "sse"`: the server speaks Streamable HTTP, and with `sse` Cursor cannot connect. Cursor does not load a new server until you approve it in the MCP settings.

### VS Code with GitHub Copilot

The file `.vscode/mcp.json`:

```
{
  "servers": {
    "fly-star-edt-mcp": {
      "type": "http",
      "url": "http://localhost:12250/mcp"
    }
  }
}
```

### Cline (VS Code extension)

```
{
  "mcpServers": {
    "fly-star-edt-mcp": {
      "type": "streamableHttp",
      "url": "http://localhost:12250/mcp"
    }
  }
}
```

### Antigravity

```
{
  "mcpServers": {
    "fly-star-edt-mcp": {
      "serverUrl": "http://localhost:12250/mcp"
    }
  }
}
```

### Claude Desktop

Claude Desktop does not take a local HTTP address directly. It needs the `mcp-remote` bridge (Node.js must be installed). In `claude_desktop_config.json`:

```
{
  "mcpServers": {
    "fly-star-edt-mcp": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://localhost:12250/mcp"]
    }
  }
}
```

### Another client

Three things are needed: the address `http://localhost:12250/mcp`, the Streamable HTTP transport and no headers. Take the rest from the client's documentation.

## Let the AI install it

For an AI client that has a terminal (for example Claude Code). Open the client in any folder, put the archive `fly-star.edt-mcp-1.2.0.zip` anywhere and send the prompt below as the first message. With your consent the AI closes EDT, installs the plugin and connects itself.

Two things an AI cannot do, they are yours: close EDT (it will ask) and sign in with Google in the EDT window (it will wait). Restarting the client after the connection is also yours.

```
Install the fly-star.edt-mcp 1.2.0 plugin into my 1C:EDT and connect it to you. Work step by step and say briefly after each step what happened. If a step fails, stop and show me the command output; do not invent workarounds.

What you need: a Windows PowerShell terminal and the archive file fly-star.edt-mcp-1.2.0.zip (do not unpack it). The archive downloads from https://github.com/FlyStarOne/1c-edt-mcp/releases without a key. If you do not know the path of the archive, ask me.

1. Find the EDT installation folder: the file 1cedtc.exe lies in it. Usually it is %LOCALAPPDATA%\1C\1cedtstart\installations\<installation name>\1cedt. If several folders fit, ask me which one to take. Check that 1cedtc.exe is there.
2. Ask me to save my work and close EDT. Wait until I answer that it is closed. Never kill EDT processes by force.
3. Install the plugin. Put in your own paths and run:
   & "<EDT folder>\1cedtc.exe" -nosplash -application org.eclipse.equinox.p2.director -repository "jar:file:/C:/path/to/fly-star.edt-mcp-1.2.0.zip!/" -installIU ru.aiedt.mcp.server.feature.feature.group -profileProperties org.eclipse.update.reconcile=true
   The jar:file: at the start of the address and the !/ at the end are required; use forward slashes in the archive path. If the plugin is already in EDT (an older version), add -uninstallIU with the same name ru.aiedt.mcp.server.feature.feature.group before -installIU. Exit code 0 means success. If the command prints nothing for a whole minute, stop that one process by its id and run it again, adding right after 1cedtc.exe the key -vm "<JDK>\bin\javaw.exe" (the JDK is under C:\Program Files\1C\1CE\components; its major version equals the value of -Dosgi.requiredJavaVersion in the 1cedt.ini file next to 1cedtc.exe).
4. Tell me: start EDT and open your project; the menu bar gets an item fly-star.edt-mcp; choose "Sign in with Google" in it and confirm the sign-in in the browser. I do this myself, you do not touch the sign-in window. Wait until I write that I am signed in and the project is open.
5. Check that the server works: repeat curl.exe http://localhost:12250/health every 5 seconds for up to two minutes until the answer contains "status":"ok" (the phase field must be ready). If my port is different, ask me which address the plugin settings show in the line "Client address".
6. Connect yourself to the server. Server name: fly-star-edt-mcp, address http://localhost:12250/mcp, transport Streamable HTTP, no headers and no token. If you are Claude Code, run: claude mcp add --transport http --scope user fly-star-edt-mcp http://localhost:12250/mcp. If you are Cursor, add to the file .cursor/mcp.json an entry fly-star-edt-mcp with the url field only (do not write the type field). If you are another client, add the entry to its MCP settings in the format that client uses, and if you are not sure of the format, ask me. Then tell me the client must be restarted, and wait.
7. After the restart call the tool get_skill with no arguments and list briefly what you can do now. If the list holds only get_skill and self_status, I am not signed in or the calls have run out: tell me so. If the tool is missing or the call fails, call self_status and show me its answer in full.

Rules: change nothing in my 1C project until I ask; never edit EDT project files (.mdo, .form, .dcs, .mxlx) by hand; do not print tokens or passwords if you meet any.
```

For reference, the manual command of step 3 of the prompt (for the very first installation):

```
& "<EDT folder>\1cedtc.exe" -nosplash `
  -application org.eclipse.equinox.p2.director `
  -repository "jar:file:/C:/path/to/fly-star.edt-mcp-1.2.0.zip!/" `
  -installIU ru.aiedt.mcp.server.feature.feature.group `
  -profileProperties org.eclipse.update.reconcile=true
```

## Lines for the project's CLAUDE.md

Add to the `CLAUDE.md` of your 1C project (or to the rules file of your client), so that the assistant works through the plugin every time:

```
## fly-star.edt-mcp
- 1C:EDT must be open with the project. MCP server: http://localhost:12250/mcp (name fly-star-edt-mcp).
- First call in a session: get_skill with no arguments.
- Before a form, a report, a query or code: docs_lookup operation=library_get id=recipe-choose-approach.
- Design: diagnostics operation=design_standard.
- If a tool is not found or a call fails: self_status.
- Never edit EDT project files (.mdo, .form, .dcs, .mxlx) by hand, only through the plugin tools.
```

The first call, `get_skill` with no arguments, returns a short overview of the tools and recipes, so the assistant learns what the plugin can do with no preparation. Details: `get_skill topic=guide` or `get_skill topic=<tool name>`.

## If it does not work

- The tool list holds only `get_skill` and `self_status`: you are not signed in or the calls have run out. Menu `fly-star.edt-mcp` → "Sign in with Google", or the plugin window, which has the subscription.
- The client does not see the server: is EDT open? Is the icon at the bottom green? Does `curl.exe http://localhost:12250/health` answer? Does the address in the client match the line "Client address" in the settings? Is the client restarted? In Cursor, is the server approved?
- Port 12250 is busy with another program: in the plugin settings change "MCP port", press Restart and write the same port into the client.
- The icon is red with EDT open: hover the mouse over it and read the reason; if it speaks of the licence, sign in with Google. If the server is stopped, press Start in the plugin settings.
- Nothing helped: call `self_status` (in the client, or ask the assistant) and send its answer to support. The support links are at the bottom of the page.
