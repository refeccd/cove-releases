# Cove

用于在手机和电脑浏览器上管理 Claude Code 会话的网页：按自定义名称将会话分组，查看对话、发送消息、回答选择题、确认权限和计划。

本仓库仅存放安装包，不包含源码。安装包位于 [Releases](https://github.com/refeccd/cove-releases/releases)。下面的命令自动下载最新版本，无需在 Releases 中手动选择。

仅支持 macOS（Apple 芯片和 Intel 均可）。

## 装之前

- **Claude Code** 需已安装、已登录且可正常使用。cove 的会话使用本机的 `claude`：依次查找环境变量 `COVE_CLAUDE_PATH` 指定的路径（执行 `cove serve --install` 时已设置的，会带给后台服务）、`~/.local/bin/claude`、`PATH`。在终端中运行 `claude --version` 能输出版本号即可。
- **Node.js**：使用「带 Node 的包」时无需准备。使用「小包」时，本机需安装 Node.js 26 或更新版本，可通过 `node --version` 查看。
- 无需安装 Go、npm，也无需下载源码。

## 安装

以下两个版本任选其一，在终端中运行：

- **带 Node 的包**（约 50 MB，无需自行安装 Node，不确定选择哪个时选择此包）：

  ```bash
  curl -fsSL https://github.com/refeccd/cove-releases/releases/latest/download/install.sh | COVE_WITH_NODE=1 sh
  ```

- **小包**（约 13 MB，使用本机的 Node 26 或更新版本）：

  ```bash
  curl -fsSL https://github.com/refeccd/cove-releases/releases/latest/download/install.sh | sh
  ```

安装脚本执行以下操作：

1. 下载与本机 Mac 对应的安装包，并按 `SHA256SUMS` 校验。使用小包时检查本机的 Node，不是 Node 26 或更新版本时报错退出，不改动已安装的程序。
2. 在登录钥匙串中创建自签名证书「cove-local-codesign」并为 cove 签名，证书已存在时直接使用。这样会话读取文稿、桌面等目录时，macOS 授予的权限在更新后仍然保留。
3. 将 `cove` 安装到 `~/.local/bin/cove`，其余文件放入 `~/.local/share/cove`。已安装过时，原程序移到 `~/.local/share/cove/previous` 保留，安装中途失败时自动恢复。
4. 安装两个后台服务（`local.cove.agentd`、`local.cove.serve`）：登录后自动启动，异常退出后自动重启，无需 `sudo`。首次安装时 macOS 可能提示「已添加后台项目」，点击允许。

`~/.local/bin` 不在 `PATH` 中时，脚本结束时会给出提示。如需在终端中使用 `cove` 命令，将该目录加入 `PATH`，或使用完整路径 `~/.local/bin/cove`。

## 打开

- 电脑：<http://localhost:7878>
- 手机：连接与电脑相同的 Wi‑Fi，打开 `http://电脑的内网 IP:7878`。内网 IP 可在「系统设置 › 网络 › Wi‑Fi › 详细信息」中查看。手机上通过「添加到主屏幕」添加后，可像 app 一样全屏打开。

首次使用时在设置页设置「项目目录」，新建分组时从该目录的子目录中选择。

**cove 不做鉴权**：同一内网中能访问该端口的设备均可查看会话内容、发送消息和删除会话。仅在可信网络中使用，不要暴露到公网。仅限本机访问时运行：`cove serve --install --addr 127.0.0.1:7878`。

## 更新

发布新版本后，网页弹出一次「Cove · 有更新」提醒，设置齿轮的右上角显示红点。

- 网页上：设置 › 维护 › 版本 中 Cove 一行的「更新」。有新版本时按钮显示为蓝色，点击后再点击「确认更新」。旁边的「检查」立即查询一次最新版本。
- 或重新运行上面的安装命令。

更新时下载与当前安装相同类型的安装包：已安装带 Node 的包时继续下载带 Node 的包，已安装小包时继续使用本机的 Node。小包更新时本机没有 Node 26 会报错，不会自动改为带 Node 的包。如需更换，运行另一条安装命令。

更新会重启两个服务，页面断开几秒后自动重连。正在运行的会话不受影响，当前轮次完成后，下一条消息使用新程序。更新中途失败时，自动回滚到原来的程序。

Claude Code 同样在 设置 › 维护 中更新（代为运行 `claude update`）。

## 装回旧版本

新版本出现问题时，可回滚到指定版本，版本号见 Releases：

```bash
curl -fsSL https://github.com/refeccd/cove-releases/releases/latest/download/install.sh | COVE_RELEASE=v0.1.0 sh
```

使用带 Node 的包时再加上 `COVE_WITH_NODE=1`。此后网页上提示有新版本时，点击「更新」会重新升级到最新版本。

## 卸载

```bash
cove serve --uninstall
rm -rf ~/.local/bin/cove ~/.local/share/cove
```

会话、分组和设置保存在 `~/.cove`，卸载、更新和重装均不会修改。不再需要时手动删除。签名证书位于「钥匙串访问」中，名称为 cove-local-codesign。

## 命令

| 命令 | 作用 |
|---|---|
| `cove serve --install [--addr 地址]` | 安装后台服务，或更换地址、端口后重新安装 |
| `cove serve --uninstall` | 停止并移除两个后台服务 |
| `cove serve --status` | 查看两个后台服务的状态 |
| `cove --help` | 用法 |

## 能做什么

- **列表**：显示所有分组和会话，顶部为「待处理」，点击其中一行可就地处理。
- **会话**：新建（可添加附件，可选择模型和思考强度）、重命名、置顶、添加标签、归档、分叉、删除。
- **对话**：按轮次查看你的消息和 Claude 的回复，思考和工具调用收起为一行，点击可查看细节。回复逐字显示。
- **发消息**：可添加附件（加号、粘贴截图、拖入文件）。Claude 忙碌时可插入本轮、排队发送或打断并发送。输入 `/` 可补全命令。
- **回答和确认**：选择题、权限确认和计划均在网页上操作。
- **提醒和推送**：会话待处理或已完成时弹出提醒。通过 https 打开并开启推送的设备在锁屏时也能收到。
- **搜索**：电脑上使用 `⌘K`，手机上点击首页的放大镜。
- **Magpie**：本机已安装 [Magpie](https://usemagpie.ai) 时，显示花费、余额和订阅额度，并可更换 Claude Code 的模型和思考强度。
- **维护**：在 设置 › 维护 中查看两个服务的状态、更新 Cove 和 Claude Code、查看日志。

## 遇到问题

- **手机无法打开**：两台设备需连接同一个 Wi‑Fi，且地址使用电脑的内网 IP。macOS 开启防火墙时，需允许 `cove` 接受传入连接。
- **电脑也无法打开**：运行 `cove serve --status`，检查两行是否均为「运行中」，并查看 `~/.cove/logs/` 中最新的日志。
- **7878 端口被占用**：运行 `cove serve --install --addr :7879`，访问地址中的端口随之更改。
- **小包报错缺少 Node 26**：安装 Node 26 后重新运行安装命令，或改用带 Node 的包。通过 nvm 安装 Node 时，需在可以调用 `node` 的终端中运行。
- **网页顶部的红字提示版本不匹配**：提示本机 Claude Code 版本过旧时，在维护中更新 Claude Code。提示 SDK 落后时，更新 Cove。
- **日志**：位于 `~/.cove/logs/`，也可在网页上的 设置 › 维护 › 日志 中查看。
