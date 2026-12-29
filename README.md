# Cove

Cove 是在手机和电脑浏览器上管理本机 Claude Code 会话的网页应用，支持按自定义名称将会话分组、查看对话、发送消息、回答选择题以及确认权限和计划。

本仓库仅提供安装包，不包含源码。各版本的安装包见 [Releases](https://github.com/refeccd/cove-releases/releases)。下文的安装命令自动下载最新版本，无需在 Releases 中手动选择。

Cove 仅支持 macOS，适用于 Apple 芯片和 Intel 处理器。

## 安装前准备

- **Claude Code**：须已安装并已登录（`claude auth status` 显示已登录），或由 Magpie 接入。Claude Code 会话使用本机的 `claude`，按以下顺序查找：环境变量 `COVE_CLAUDE_PATH` 指定的路径（执行 `cove serve --install` 时已设置的，会传给后台服务）、`~/.local/bin/claude`、`PATH`。在终端中运行 `claude --version` 能输出版本号即可。
- **Node.js**：使用含 Node 运行时的安装包时无需准备。使用不含 Node 运行时的安装包时，本机须安装 Node.js 26 或更高版本，可运行 `node --version` 查看。
- 无需安装 npm，也无需下载源码。

## 安装

在终端中运行以下任一命令：

- **含 Node 运行时的安装包**（约 45 MB，无需另行安装 Node，推荐）：

  ```bash
  curl -fsSL https://github.com/refeccd/cove-releases/releases/latest/download/install.sh | COVE_WITH_NODE=1 sh
  ```

- **不含 Node 运行时的安装包**（约 7 MB，使用本机的 Node 26 或更高版本）：

  ```bash
  curl -fsSL https://github.com/refeccd/cove-releases/releases/latest/download/install.sh | sh
  ```

安装脚本依次执行以下步骤：

1. 下载与本机处理器对应的安装包，并按 `SHA256SUMS` 校验。使用不含 Node 运行时的安装包时检查本机的 Node，版本低于 Node 26 时报错退出，已安装的程序保持不变。
2. 将 `cove` 安装到 `~/.local/bin/cove`，其余文件安装到 `~/.local/share/cove`。已安装过时，原程序移至 `~/.local/share/cove/previous` 保留，安装中途失败时自动恢复。
3. 安装后台服务 `local.cove.server`（托管会话并提供网页）：登录后自动启动，异常退出后自动重启，无需 `sudo`。首次安装时 macOS 显示「后台活动」通知，说明 cove 可在后台运行，无需处理。
4. 将 Mac 应用安装到 `~/Applications/Cove.app`。需要 macOS 26.2 或更高版本，低于此版本时跳过，继续使用浏览器。是否已安装见网页的「设置 › 维护 › 版本」。

`~/.local/bin` 不在 `PATH` 中时，脚本结束时给出提示。如需在终端中直接使用 `cove` 命令，请将该目录加入 `PATH`，或使用完整路径 `~/.local/bin/cove`。

## 访问

- 电脑：<http://localhost:7878>，或在启动台中打开 Cove 应用
- 手机：连接与电脑相同的 Wi‑Fi，访问 `http://电脑的内网 IP:7878`。内网 IP 可在「系统设置 › 网络 › Wi‑Fi › 详细信息」中查看。在手机浏览器中选择「添加到主屏幕」后，可像 app 一样全屏打开。

首次使用时，请在设置页中设置「项目目录」，新建分组时从该目录的子目录中选择。

**Cove 不进行身份验证**：同一内网中能访问该端口的设备均可查看会话内容、发送消息和删除会话。请仅在可信网络中使用，不要暴露到公网。如需仅允许本机访问，运行 `cove serve --install --addr 127.0.0.1:7878`。

在 Magpie 中开启「浏览器访问」后，能打开 Cove 的设备均可通过 Magpie 网页版查看 Magpie 中保存的 API 密钥并修改其设置，不需要登录。不需要时请保持关闭。

## 更新

发布新版本后，网页弹出一次「Cove · 有更新」提醒，设置齿轮右上角显示红点。可通过以下任一方式更新：

- 在网页的「设置 › 维护 › 版本」中点击 Cove 一行的「更新」，再点击「确认更新」。有新版本时该按钮显示为蓝色。点击旁边的「检查」可立即查询最新版本。
- 重新运行上文的安装命令。

网页上的更新下载与当前安装相同类型的安装包。使用不含 Node 运行时的安装包时，如本机的 Node 低于 Node 26，更新报错退出，不会自动改用含 Node 运行时的安装包。如需更换安装包类型，运行对应的安装命令。

更新时后台服务重新启动，页面断开数秒后自动重新连接。正在运行的会话不受影响，当前一轮结束后，下一条消息由新程序处理。更新中途失败时自动恢复原程序。

Claude Code 的版本跟随 Cove：每个 Cove 版本配套一个 Claude Code 版本，后台服务自动把本机的 Claude Code 切到这个版本，并关掉它自己的自动更新（用官方安装程序或 npm 全局安装的）。Cove 更新后，Claude Code 随之换成新的配套版本。

## 回退到旧版本

新版本出现问题时，可回退到指定版本，版本号见 Releases：

```bash
curl -fsSL https://github.com/refeccd/cove-releases/releases/latest/download/install.sh | COVE_RELEASE=v0.34.0 sh
```

使用含 Node 运行时的安装包时，另加 `COVE_WITH_NODE=1`。回退后，网页提示有新版本时点击「更新」，即升级到最新版本。

## 卸载

```bash
cove serve --uninstall
rm -rf ~/.local/bin/cove ~/.local/share/cove ~/Applications/Cove.app
```

提示有定时任务的会话时，这些会话进程不会自行退出，按提示运行 `kill` 结束它们。

会话、分组和设置保存在 `~/.cove`，卸载、更新和重新安装均不修改该目录，不再需要时请手动删除。

## 命令

| 命令 | 说明 |
|---|---|
| `cove serve --install [--addr 地址]` | 安装后台服务，或更换监听地址、端口后重新安装 |
| `cove serve --uninstall` | 停止并移除后台服务 |
| `cove serve --status` | 查看后台服务的状态 |
| `cove --help` | 查看用法 |

## 功能

- **列表**：显示所有分组和会话，顶部为「待处理」，点击其中一行可就地处理。
- **会话**：新建（可选择模型和思考强度，添加附件）、置顶、重命名、标签、分叉、压缩上下文、归档、删除。
- **对话**：按轮次显示用户的消息和 agent 的回复，思考和工具调用收起为一行，点击可查看详情。回复逐字显示。
- **文件预览**：点击对话中提到的文件、图片和文件夹即可查看。电脑上默认分屏显示，对话留在左侧，可边看边发消息，也可在「设置 › 对话 › 文件预览」中改为全屏。
- **发送消息**：可通过加号、粘贴截图或将文件拖到页面上添加附件。会话运行中时，可选择插入本轮、排队发送或打断并发送。输入 `/` 可补全命令。
- **回答和确认**：选择题、权限确认和计划确认均可在网页上完成。
- **提醒和推送**：会话待处理或已完成时弹出提醒。通过 https 访问并开启推送的设备，锁屏时也能收到通知。Mac 应用无需 https，运行期间即可收到通知。
- **搜索**：电脑上使用 `⌘K`，手机上点击首页的放大镜。
- **Magpie**：本机已安装 [Magpie](https://usemagpie.ai) 时，显示花费、余额和订阅额度，并可更换 Claude Code 的模型和思考强度。在 Magpie 的「设置 › 网络与共享 › 浏览器访问」中开启后，可在 Cove 中打开 Magpie 网页版，修改全部设置。
- **维护**：在「设置 › 维护」中查看后台服务的状态、更新 Cove 和 Claude Code，调整会话进程和日志的设置。

## 常见问题

- **手机无法访问**：两台设备须连接同一个 Wi‑Fi，且地址使用电脑的内网 IP。macOS 已开启防火墙时，须允许后台服务所用的 `node` 接受传入连接。
- **电脑无法访问**：运行 `cove serve --status`，确认后台服务为「运行中」，并查看 `~/.cove/logs/` 中最新的日志。
- **7878 端口被占用**：运行 `cove serve --install --addr :7879`，访问地址中的端口随之更改。
- **提示缺少 Node 26**：安装 Node 26 后重新运行安装命令，或改用含 Node 运行时的安装包。通过 nvm 安装 Node 时，须在能调用 `node` 的终端中运行安装命令。
- **更换了本机的 Node 版本**：运行 `cove serve --install`，后台服务改用新版本。使用 Node 官方构建的版本（nvm 安装的即是）时，macOS 授予的文件夹权限保留，不再重新询问。
- **网页顶部提示版本不匹配**：提示本机 Claude Code 版本过旧时，在「设置 › 维护」中更新它。提示 SDK 版本落后时，更新 Cove。
- **日志**：位于 `~/.cove/logs/`，也可在网页的「设置 › 日志」中查看。
