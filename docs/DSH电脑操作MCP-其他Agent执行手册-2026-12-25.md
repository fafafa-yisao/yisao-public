# 给正在读这份文档的 Agent：把 DSH「自动电脑操作」接入你自己

> 读者：准备给**自己**增加桌面操作工具的其他 Agent。请把本文当作任务说明执行，不需要事先了解 DSH。
>
> 适用：Windows 主机上的 MCP stdio 客户端。编写时在 DSH Desktop **0.3.0-rc.5** 上实测；你机器上的版本和安装位置可以不同，以你实际找到的为准。
>
> 目标结果：**你**通过 MCP 获得 DSH 的 Computer Use 工具，可以在后续任务里截图、点击、输入和操作本机应用。
>
> 例外：如果你本身就是 DSH 里的一个会话，先检查自己的工具列表有没有 `cua_run_code`；没有的话应让使用者在 DSH 设置里开启「自动电脑操作」（或在你的 preset 中挂载 Computer Use），不需要按本文配置 MCP。

## 0. 一句话方案

DSH 安装包自带了一个 MCP stdio 服务器。**不要写插件、不要装包、不要动 DSH 的插件页或 Desktop profile。** 在你**自己的 MCP 客户端配置**里新增一个 stdio 服务器 `dsh_cua`，直接启动 DSH 安装包里的这个服务器即可。它会给你三个工具：

- `cua_get_api_reference`：返回当前平台完整的 `cua` API 参考；
- `cua_run_code`：在带全局 `cua` 对象的 TypeScript REPL 里运行程序；
- `cua_reset`：清空程序环境，重新开始。

一个 stdio 连接就是一个独立的 Agent 工作环境；同一连接内程序状态、应用对象、窗口对象会保留。模型是你自己的模型，DSH 只提供执行工具。

## 1. 你的完成标准（做完要逐项回报）

1. **协议预检通过**：用本文的 `probe-cua-mcp.cjs` 做 MCP `initialize`、`tools/list`、`tools/call cua_get_api_reference`，输出 `ALL OK`。
2. **配置已持久化**：已把 `dsh_cua` 服务器加进你自己的 MCP 配置文件；原文件已备份、已有其他服务器未被覆盖、配置文件语法有效。
3. **自己的工具列表能看见并调用它**：你的工具列表里出现三个工具（名字可能带客户端前缀），并且你能调用 `cua_get_api_reference` 得到参考文本。
   - 如果你的客户端必须重启或开新会话才会加载新 MCP，就明确告诉使用者：配置和协议预检已完成，请**重启/新开会话**；重启后再按第 6 节验收。不要谎称当前回合已经可用。
4. **汇报**：配置文件路径、备份路径、预检输出、你自己的工具是否已经可用、未解决的问题。

**此次对接不需要做真实桌面操作。** 预检只调用只读的 `cua_get_api_reference`，不调用 `cua_run_code`。

## 2. 边界（不要做的事）

- 不要启用 `@deepseek-ai/dsh-cua-mcp` 这个组合包到 DSH 的 Desktop profile，也不要给 DSH 改配置。它是独立的 `cua-mcp` profile，会和 `dsh-base` 的行 id 冲突。
- 不要往 DSH Desktop 现有的 profile 或 home 里写任何东西。给这个 MCP 服务器一个**新的独立 `DSH_HOME`**，具体怎么选见第 3 节。
- 不要修改你**自己进程**的 `DSH_HOME` 等环境变量；这些值只写进你所添加的 MCP server 条目的 `env` 里。
- 不要覆盖已有 MCP 配置，不要破坏其他服务器。先备份，再合并。
- 不要为了让测试通过就把授权改成无确认。`DSH_CUA_CONSENT=allow` 意味着无需人工确认即可操作应用和指针；只有使用者明确授权无人值守桌面操作时才可设置。
- 不要调用 `cua_run_code` 做预检；它可能触碰真实桌面或触发授权。等使用者真正要你操作电脑时再调用，并且先调用 `cua_get_api_reference` 学习 API。

## 3. 先找到或决定这几样东西（不要照抄别人的绝对路径）

下面用 `<DSH_INSTALL>`、`<DSH_HOME>`、`<WORKSPACE>` 表示**你在这台机器上自己确认过的 Windows 绝对路径**。写配置前必须替换成真实值，不能把尖括号原样写进去。

### 3.1 找到 DSH 安装目录 `<DSH_INSTALL>`

优先用你掌握的信息（环境变量、开始菜单快捷方式、正在运行的 DSH 进程、使用者告诉你的位置）。Windows 上常见的默认安装目录是：

```text
%LOCALAPPDATA%\Programs\DeepSeek Harness
```

先检查这个默认位置；不存在就自己找：

- 看有没有 `DSH_INSTALL_DIR` 或 `DSH_NODE_EXECUTABLE` 环境变量；
- 看正在运行的 `DeepSeek Harness.exe` 的进程路径，或开始菜单快捷方式的目标；
- 在 `%LOCALAPPDATA%\Programs`、`%ProgramFiles%` 等常见位置按 `DeepSeek Harness.exe` 找；不要无边界地扫全盘。

找到后确认下面这些文件确实位于这个目录下（相对路径不变）：

| 需要的文件 | 相对于 `<DSH_INSTALL>` 的路径 |
|---|---|
| DSH 桌面程序 | `DeepSeek Harness.exe` |
| DSH CLI 包装器（可选，用于验证/排错） | `resources\runtime\cli\bin\dsh.cmd` |
| 随附的 MCP 入口 | `resources\app.asar\dsh\node_modules\@deepseek-ai\dsh-desktop-host\lib\cli.js` |

验证版本（应打印一个版本号，例如 `0.3.0-rc.5`）：

```powershell
& "<DSH_INSTALL>\resources\runtime\cli\bin\dsh.cmd" --version
```

- 如果你找到的 DSH 没有 `dsh-cua-mcp`（预检里没有那三个工具），不要硬接，报告版本不满足。
- 如果你根本找不到 DSH Desktop，停止并告诉使用者：需要先在你的机器上安装带 `dsh-cua-mcp` 的 DSH；不要擅自下载安装。
- 如果你的机器上有可用的 `dsh` CLI（`dsh --version` 正常）且它带有 `cua-mcp` profile，也可以在最终配置里用 `dsh --profile cua-mcp` 代替下文描述的直接启动方式。本文的预检脚本按 Desktop 的目录结构写。

### 3.2 选择独立 `DSH_HOME` `<DSH_HOME>`

给这个 MCP 服务器**新建一个专用的绝对目录**，不要指向任何已有的 DSH home 或 Desktop profile。推荐：

```text
<你的用户主目录>\.dsh-cua
```

- 请自己算出真实绝对路径（例如用 `os.homedir()` 或 `$env:USERPROFILE`），写进配置时用字面量，不要写 `%USERPROFILE%` 或 `~`。
- 如果该目录已经存在且不是本次创建的，不要清空它；换一个全新的目录名。
- 首次启动时它会被自动创建，里面会生成 `profiles\cua-mcp`、会话和授权记录。这是正常的。
- 建议把它放在你的用户目录下，而不是项目目录里。

### 3.3 选择程序工作区 `<WORKSPACE>`

这个路径是 `cua_run_code` 程序启动的目录，也是它默认 `workspace-write` 沙箱可写的根。**由你自己找：**

- 首选你当前正在工作的项目目录的绝对路径（你的命令执行工具里显示的 cwd），也就是你被允许改动的项目目录；
- 如果你当前没有明确项目，或不想让 DSH 程序在该项目里运行，就用 `<DSH_HOME>\workspace` 这样的专用空目录；
- 必须是绝对路径、存在（或允许创建）且可写。

这只是 DSH `cua_run_code` 程序的沙箱根，不影响你原有的普通工具。

### 3.4 找可用的 Node 来运行预检脚本

预检脚本只需要 Node.js（内置模块）。优先使用你已有的 `node`；如果需要，在这台机器上找：

- `where.exe node` 或你所用 shell 的 `Get-Command node`；
- 如果 DSH Desktop 的运行时已经解包，它自己通常也带一个 console Node：在 `<你的 DSH 用户目录>\dsh-runtimes` 下找 `node.exe`（不要往 `app.asar` 里找）。
- 不要为了这个预检擅自下载软件；找不到就把预检脚本给使用者或换一个你有的能启动子进程、读写 stdin/stdout 的脚本语言实现同样的 MCP 握手。

## 4. 协议预检（改配置之前先做）

把下面代码保存为一个临时文件，例如放进你的项目临时目录：`<你的临时目录>\probe-cua-mcp.cjs`。

```js
// probe-cua-mcp.cjs — 只读预检：不调用 cua_run_code，不操作桌面
// 用法: node probe-cua-mcp.cjs <DSH_INSTALL> <DSH_HOME> <WORKSPACE>
// 三个参数都可省略：安装目录默认找 %LOCALAPPDATA%\Programs\DeepSeek Harness，
// DSH_HOME 默认是用户主目录\.dsh-cua，WORKSPACE 默认是当前工作目录。
const { spawn } = require('node:child_process');
const fs = require('node:fs');
const os = require('node:os');
const path = require('node:path');

const localAppData = process.env.LOCALAPPDATA || path.join(os.homedir(), 'AppData', 'Local');
const install = path.resolve(process.argv[2] || process.env.DSH_CUA_DSH_INSTALL || path.join(localAppData, 'Programs', 'DeepSeek Harness'));
const home = path.resolve(process.argv[3] || path.join(os.homedir(), '.dsh-cua'));
const workspace = path.resolve(process.argv[4] || process.cwd());

const exe = path.join(install, 'DeepSeek Harness.exe');
const cliJs = path.join(install, 'resources', 'app.asar', 'dsh', 'node_modules', '@deepseek-ai', 'dsh-desktop-host', 'lib', 'cli.js');

if (!fs.existsSync(exe)) {
  console.error('找不到 DSH 程序: ' + exe);
  console.error('请确认 DSH 安装目录，并把它作为第 1 个参数传入。');
  process.exit(2);
}
if (!fs.existsSync(path.join(install, 'resources', 'app.asar'))) {
  console.error('找不到 DSH 的 resources\\app.asar: ' + install);
  process.exit(2);
}
console.log('DSH install:', install);
console.log('DSH_HOME:', home);
console.log('DSH_CUA_WORKSPACE:', workspace);

const env = {
  ...process.env,
  ELECTRON_RUN_AS_NODE: '1',
  DSH_HOME: home,
  DSH_CUA_WORKSPACE: workspace,
  DSH_CUA_CONSENT: 'elicit',
};

const child = spawn(exe, ['--expose-internals', cliJs, '--profile', 'cua-mcp'], {
  env, stdio: ['pipe', 'pipe', 'pipe'], windowsHide: true,
});
child.stdin.on('error', () => {});

let buf = '';
let stderr = '';
let nextId = 0;
const pending = new Map();
let markExited;
const exited = new Promise((resolve) => { markExited = resolve; });

child.stderr.setEncoding('utf8');
child.stderr.on('data', (d) => { stderr += d; });
child.stdout.setEncoding('utf8');
child.stdout.on('data', (d) => {
  buf += d;
  let i;
  while ((i = buf.indexOf('\n')) >= 0) {
    const line = buf.slice(0, i).trim();
    buf = buf.slice(i + 1);
    if (!line) continue;
    let msg;
    try { msg = JSON.parse(line); } catch { continue; }
    const p = msg.id !== undefined && pending.get(msg.id);
    if (p) {
      pending.delete(msg.id);
      clearTimeout(p.timer);
      if (msg.error) p.reject(new Error('JSON-RPC error: ' + JSON.stringify(msg.error)));
      else p.resolve(msg.result);
    }
  }
});
child.on('exit', (code, signal) => markExited({ code, signal }));
child.on('error', (err) => {
  for (const [, p] of pending) { clearTimeout(p.timer); p.reject(err); }
  pending.clear();
  markExited({ code: -1, signal: String(err) });
});

function rpc(method, params) {
  const id = ++nextId;
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => {
      pending.delete(id);
      reject(new Error('等待 ' + method + ' 超时。服务器 stderr:\n' + stderr.slice(-2000)));
    }, 60000);
    pending.set(id, { resolve, reject, timer });
    child.stdin.write(JSON.stringify({ jsonrpc: '2.0', id, method, params }) + '\n');
  });
}

(async () => {
  try {
    const init = await rpc('initialize', {
      protocolVersion: '2025-06-18',
      capabilities: {},
      clientInfo: { name: 'cua-mcp-probe', version: '1.0.0' },
    });
    console.log('PASS initialize:', init.serverInfo && init.serverInfo.name, init.serverInfo && init.serverInfo.version);
    child.stdin.write(JSON.stringify({ jsonrpc: '2.0', method: 'notifications/initialized' }) + '\n');

    const list = await rpc('tools/list', {});
    const names = (list.tools || []).map((t) => t.name);
    console.log('PASS tools/list:', names.join(', '));
    for (const need of ['cua_get_api_reference', 'cua_run_code', 'cua_reset']) {
      if (!names.includes(need)) throw new Error('缺少工具: ' + need);
    }

    const ref = await rpc('tools/call', { name: 'cua_get_api_reference', arguments: {} });
    if (ref.isError) throw new Error('cua_get_api_reference 返回了 isError');
    const text = (ref.content || []).filter((c) => c.type === 'text').map((c) => c.text).join('\n');
    if (text.length < 1000) throw new Error('API 参考文本异常地短: ' + text.length);
    console.log('PASS cua_get_api_reference:', text.length, 'chars');
    console.log('ALL OK — 未调用 cua_run_code，未操作桌面。');
  } catch (err) {
    console.error('FAIL:', err.message);
    console.error('server stderr:', stderr.slice(-4000));
    process.exitCode = 1;
  } finally {
    child.stdin.end();
    const result = await Promise.race([
      exited,
      new Promise((r) => setTimeout(() => r('timeout'), 5000)),
    ]);
    if (result === 'timeout') { console.log('WARN: stdin 关闭后服务器 5 秒未退出，已终止。'); child.kill(); }
  }
})();
```

用你第 3 节得到的真实路径运行（三个参数顺序：安装目录、DSH_HOME、工作区；不传时也有默认值，但显式传最稳）：

```text
node "<你保存探针的路径>\probe-cua-mcp.cjs" "<DSH_INSTALL>" "<DSH_HOME>" "<WORKSPACE>"
```

预期输出（版本号、路径和字符数会随你的机器而变）：

```text
DSH install: <你机器上的安装目录>
DSH_HOME: <你选的 DSH_HOME>
DSH_CUA_WORKSPACE: <你选的工作区>
PASS initialize: dsh_cua 0.3.0-rc.5
PASS tools/list: cua_get_api_reference, cua_run_code, cua_reset
PASS cua_get_api_reference: 16564 chars
ALL OK — 未调用 cua_run_code，未操作桌面。
```

- 首次运行会创建 `<DSH_HOME>` 和里面的 `profiles\cua-mcp`，这是正常的。
- 做一次性实验可以用 `%TEMP%` 下的空目录作为第 2、3 个参数，避免动正式目录。
- **`ALL OK` 之后再改 MCP 配置。** 如果预检失败，看第 7 节；不要把坏配置塞进客户端。

## 5. 把服务器加入你自己的 MCP 配置

**先确定你自己的 MCP 客户端怎么配置，以及配置文件在哪。** 你应当查自己的文档、帮助、设置入口或环境变量；不要使用别人的配置路径，也不要猜着改不相关的文件。不同的 MCP 客户端形态不同：可能是 `mcpServers` JSON、YAML/TOML、启动参数、专用命令或图形界面。你只需要把下面的**同一个 stdio 服务器**表达成你客户端支持的形式。

逻辑定义：

| 字段 | 值 |
|---|---|
| server 名 / key | `dsh_cua` |
| transport | `stdio`（如果客户端要求写） |
| command | `<DSH_INSTALL>\DeepSeek Harness.exe` |
| args | `["--expose-internals", "<DSH_INSTALL>\\resources\\app.asar\\dsh\\node_modules\\@deepseek-ai\\dsh-desktop-host\\lib\\cli.js", "--profile", "cua-mcp"]` |
| env `ELECTRON_RUN_AS_NODE` | `1` |
| env `DSH_HOME` | `<DSH_HOME>`（你 3.2 选的绝对路径） |
| env `DSH_CUA_WORKSPACE` | `<WORKSPACE>`（你 3.3 选的绝对路径） |
| env `DSH_CUA_CONSENT` | `elicit`（先别改成 `allow`） |

如果客户端接受 `mcpServers` 这种 JSON 结构，最后展开的样子如下。**尖括号占位符要换成你的真实路径；JSON 里的反斜杠要正确转义**——最好用你的配置工具或 JSON 序列化写入，不要手抄转义：

```json
{
  "mcpServers": {
    "dsh_cua": {
      "command": "<DSH_INSTALL>\\DeepSeek Harness.exe",
      "args": [
        "--expose-internals",
        "<DSH_INSTALL>\\resources\\app.asar\\dsh\\node_modules\\@deepseek-ai\\dsh-desktop-host\\lib\\cli.js",
        "--profile",
        "cua-mcp"
      ],
      "env": {
        "ELECTRON_RUN_AS_NODE": "1",
        "DSH_HOME": "<DSH_HOME>",
        "DSH_CUA_WORKSPACE": "<WORKSPACE>",
        "DSH_CUA_CONSENT": "elicit"
      }
    }
  }
}
```

如果你的客户端需要 `type: "stdio"` 或自己的超时/预加载字段，按你的客户端要求加上；不要遗漏 `command`、`args` 和 `env`。不要省略 `ELECTRON_RUN_AS_NODE=1`。

**合并配置的规则：**

1. 确认你要改的是**你自己**的 MCP 配置。先解析出真实绝对路径，确认文件存在/属于你；如果不确定，就查阅自身文档或问使用者。
2. 改前把原文件复制备份成 `<原文件名>.bak-<时间戳>`；如果是 JSON/TOML 先确认它原本能解析。
3. 只新增（或更新）名为 `dsh_cua` 的条目。已有其他服务器、其他无关设置一律保留。
4. 写回后做语法校验：例如 JSON 用 `Get-Content -Raw <file> | ConvertFrom-Json` 或你自己的解析器；只要解析失败就恢复备份。
5. 如果配置格式或入口只有 GUI/不允许你改自己，保留这段逻辑定义和预检结果，交给使用者添加；说明你需要他完成后重启/重载你。

## 6. 验收（从“配置好了”到“我真的能用”）

1. **协议层**：第 4 节预检输出 `ALL OK`。
2. **配置层**：目标配置文件已保存且语法有效；备份存在；其他 server 条目没变；再次打开文件确认 `dsh_cua` 存在。
3. **工具层**：在你自己的工具列表里找名字包含 `cua_get_api_reference`、`cua_run_code`、`cua_reset` 的条目（可能带客户端前缀）。
   - 能调用时，调用 `cua_get_api_reference`（无参数），应得到一大段以 `## cua API reference` 开头的文本。长度随平台/版本变（编写环境 Windows / 0.3.0-rc.5 约 16,564 字符）。**到这一步就完成接入了。**
   - 如果当前回合工具列表里还没有它们，说明你的客户端要重载：告诉使用者重开一个会话来加载新的 MCP；把“配置 + 预检已完成、待会话重载后验收”写进汇报，不要把未加载说成失败或成功。
4. **可选、需明确同意后**：由使用者让你真正使用电脑时，再调用 `cua_run_code`。第一次应先根据 `cua_get_api_reference` 的规则确认能力；不要为了测试去乱点桌面。

## 7. 排错

| 现象 | 先检查什么 |
|---|---|
| 预检报“找不到 DSH 程序/app.asar” | 你的 `<DSH_INSTALL>` 不对。用第 3.1 节的方法核实 `DeepSeek Harness.exe` 与 `resources\app.asar` 是否在；把正确的目录作为第 1 个参数传入。 |
| 预检 spawn/ENOENT/EINVAL，或客户端日志里是命令找不到 | 确认配置里用的是**你机器上**的绝对路径，且包含空格的路径被正确转义/作为一个参数。不要只写裸 `dsh`：它未必在 PATH。确保环境里有 `ELECTRON_RUN_AS_NODE=1`。 |
| 预检启动即退出 / 没有输出 | 单独跑 `<DSH_INSTALL>\resources\runtime\cli\bin\dsh.cmd --version`，应打印版本号。再看预检失败时打印的 server stderr。 |
| `initialize` 成功但缺少 `cua_run_code`（只剩另两个）或调用它 `unknown tool` | 通常提供方/helper 没起来或版本太旧；看 server stderr。确认用了全新的独立 `DSH_HOME`；可换一个全新空目录重试，不要复制坏掉的 profile。仍失败就报告版本/安装问题。 |
| `cua_get_api_reference` 返回 isError 或不到 1000 字符 | 可能启动成了别的 server、路径拼错或版本不匹配；重新确认 command/args 指向 `<DSH_INSTALL>` 里的 DSH。 |
| 第一次调用 `cua_run_code` 被授权挡下，或提示需要 elicitation | 默认 `DSH_CUA_CONSENT=elicit` 会通过 MCP elicitation 向客户端要应用/指针授权；不支持 elicitation 的客户端会报错。只有使用者明确同意无人值守后，才把该 MCP 条目的 `DSH_CUA_CONSENT` 改成 `allow`，然后重载配置。 |
| 报 `SESSION_LOCKED` | 桌面锁屏了，让使用者解锁后再操作。 |
| 工具调用超时 | 若你的客户端支持服务器级超时，把它设到至少 10 分钟（600000 ms / 600 秒）；`cua_run_code` 的 `timeoutMs` 也要合适。 |
| 客户端不认识这个 MCP、不支持 stdio，或不能重载 | 保留已验证的配置参数和预检结果，告诉使用者手动添加 / 重启客户端。这是客户端限制，不是协议失败。 |

## 8. 给使用者回的最终报告（模板）

```text
已配置 MCP 服务器 dsh_cua。
- 我找到的 DSH 安装目录：<绝对路径>
- 我选定的 DSH_HOME：<绝对路径>
- 我选定的程序工作区：<绝对路径>
- 修改的配置文件：<绝对路径>
- 备份：<绝对路径>
- 协议预检：initialize / tools/list / cua_get_api_reference 全部 PASS
  - 服务器 dsh_cua <版本>，cua API reference 共 N 字符
- 我自己的工具列表：<已出现三个工具 / 需重启或新开会话后加载>
- 改动范围：仅新增 dsh_cua；其他 MCP 服务器未改
- 未调用 cua_run_code，未操作桌面，未修改 DSH Desktop profile
- 需要你做的：<无 / 重启客户端 / 在客户端批准项目 MCP / 其他>
```

## 9. 备选启动方式与参数说明（仅排错时看）

- DSH 的 CLI 包装器位于 `<DSH_INSTALL>\resources\runtime\cli\bin\dsh.cmd`，参数是 `--profile cua-mcp`。如果某个客户端能正确拉起 `.cmd`，也可以用 `dsh.cmd --profile cua-mcp` 代替上面的直接启动方式。在编写本文的 Windows 环境中，两种启动方式都实测完成了 `initialize` + `tools/list`。
- 该包装器内部做的就是：设 `ELECTRON_RUN_AS_NODE=1`，然后 `DeepSeek Harness.exe --expose-internals <cli.js> --profile cua-mcp`。以后 DSH 升级若目录变了，可重新读这个 `.cmd` 文件得到等价参数。
- 环境变量含义：
  - `DSH_HOME`：这个独立 MCP profile 的资料目录。不要指向 DSH Desktop 现有的 home。
  - `DSH_CUA_WORKSPACE`：程序的启动目录，也是默认 `workspace-write` 沙箱可写的根；必须绝对路径。用你 3.3 节选定的目录。
  - `DSH_CUA_CONSENT`：`elicit`（默认，向 MCP 客户端要授权）或 `allow`（无人值守直接放行）。先 `elicit`。
  - `DSH_PERMISSION_MODE`：不设即默认 `workspace-write`；不建议为了对接就设 `danger-full-access`。
- DSH 安装包内的权威说明（只读，位于你的 `<DSH_INSTALL>` 内）：`resources\app.asar\dsh\node_modules\@deepseek-ai\dsh-cua-mcp\README.zh.md`。
