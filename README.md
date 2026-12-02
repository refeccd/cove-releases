# Cove

在手机、电脑浏览器上管理 Claude Code 会话的网页：按你起的名字把会话分组，看对话、发消息、回答选择题、确认权限和计划。

这个仓库只放安装包，在 [Releases](https://github.com/refeccd/cove-releases/releases) 里，不放源码。下面的命令会自动下载最新版，不用自己去 Releases 里挑。

只支持 macOS（Apple 芯片和 Intel 都行）。

## 装之前

- **Claude Code** 要装好、登录、能用。cove 的会话用的就是本机的 `claude`：先找 `~/.local/bin/claude`，再找 `PATH` 里的，也可以用环境变量 `COVE_CLAUDE_PATH` 指定。在终端里运行 `claude --version` 能打印出版本就行。
- **Node.js**：选「带 Node 的包」就不用管；选「小包」的，机器上要有 Node.js 24 或更新（`node --version` 看）。
- 不用装 Go、npm，也不用下载源码。

## 安装

两个版本选一个，在终端里运行：

- **带 Node 的包**（约 50 MB，不用自己装 Node，不知道选哪个就选它）：

  ```bash
  curl -fsSL https://github.com/refeccd/cove-releases/releases/latest/download/install.sh | COVE_WITH_NODE=1 sh
  ```

- **小包**（约 13 MB，用机器上的 Node 24 或更新）：

  ```bash
  curl -fsSL https://github.com/refeccd/cove-releases/releases/latest/download/install.sh | sh
  ```

安装脚本会：

1. 下载这台 Mac 对应的安装包，按 `SHA256SUMS` 校验。
2. 在登录钥匙串里建一张自签名证书「cove-local-codesign」并给 cove 签名（已经有就直接用）。这样会话读文稿、桌面这些地方时，macOS 给的授权更新后还在。
3. 把 `cove` 装到 `~/.local/bin/cove`，其余放进 `~/.local/share/cove`。
4. 装两个后台服务（`local.cove.agentd`、`local.cove.serve`）：登录后自动启动，挂了自动拉起，不用 `sudo`。第一次装 macOS 可能提示「已添加后台项目」，点允许。

`~/.local/bin` 不在 `PATH` 里时，脚本最后会提醒；要在终端里用 `cove` 命令，把它加进 `PATH`，或者用完整路径 `~/.local/bin/cove`。

## 打开

- 电脑：<http://localhost:7878>
- 手机：和电脑连同一个 Wi‑Fi，打开 `http://电脑的内网 IP:7878`。内网 IP 在「系统设置 › 网络 › Wi‑Fi › 详细信息」里看。手机上「添加到主屏幕」能像 app 一样全屏打开。

第一次用先在设置页设「项目目录」，新建分组时从它下面的子目录里选。

**cove 不做鉴权**：同一个内网里能连上这个端口的设备，都能看会话内容、发消息、删会话。只在自己信任的网络里用，不要暴露到公网。只给本机用的话：`cove serve --install --addr 127.0.0.1:7878`。

## 更新

- 网页上：设置 › 维护 › Cove › 更新。有新版时按钮是蓝的，点一下再点「确认更新」。旁边的「检查」马上查一次最新版本。
- 或者再运行一次上面的安装命令。

装过哪个版本，更新就下载哪个版本：带 Node 的继续带 Node，小包继续用机器上的 Node。小包更新时机器上没有 Node 24 会报错，不会自己换成大包；想换就运行另一条安装命令。

更新会重启两个服务，页面断开几秒后自己连回来。正在干活的会话不受影响，这一轮做完后下一条消息用新程序。更新到一半失败时，会自动换回原来的程序。

Claude Code 自己也在 设置 › 维护 里更新（替你跑 `claude update`）。

## 装回旧版本

新版本有问题时，可以装回指定的版本（版本号在 Releases 里看）：

```bash
curl -fsSL https://github.com/refeccd/cove-releases/releases/latest/download/install.sh | COVE_RELEASE=v0.1.0 sh
```

用带 Node 的包再加 `COVE_WITH_NODE=1`。之后网页上看到有新版，点「更新」又会回到最新版。

## 卸载

```bash
cove serve --uninstall
rm -rf ~/.local/bin/cove ~/.local/share/cove
```

会话、分组和设置在 `~/.cove`，卸载、更新、重装都不会动；不要了再自己删。签名证书在「钥匙串访问」里，名字是 cove-local-codesign。

## 命令

| 命令 | 作用 |
|---|---|
| `cove serve --install [--addr 地址]` | 装成后台服务，或者换地址、端口后重装 |
| `cove serve --uninstall` | 停掉并去掉两个后台服务 |
| `cove serve --status` | 两个后台服务的状态 |
| `cove --help` | 用法 |

## 能做什么

- **列表**：所有分组和会话，最上面是「等你处理」，点一行就地处理。
- **会话**：新建（能带附件，选权限模式、模型、思考强度）、改名、置顶、打标签、归档、分叉、撤销文件改动、删除。
- **对话**：按轮次看你的消息和 Claude 的回复，思考、工具调用收成一行，点开看细节；回复逐字显示。
- **发消息**：带附件（加号、粘贴截图、拖进来）；Claude 正忙时能插入本轮、排队发送或打断并发送；输入 `/` 补全命令。
- **回答和确认**：选择题、权限确认、计划都在网页上点。
- **提醒和推送**：会话等你处理、已完成时弹提醒；用 https 打开、开了推送的设备锁屏也收得到。
- **搜索**：电脑上 `⌘K`，手机上点首页的放大镜。
- **Magpie**：本机装了 [Magpie](https://usemagpie.ai) 时，显示花费、余额、订阅额度，能换 Claude Code 的模型和思考强度。
- **维护**：设置 › 维护 里看两个服务的状态、更新 Cove 和 Claude Code、看日志。

## 遇到问题

- **手机打不开**：两台设备要在同一个 Wi‑Fi，地址用电脑的内网 IP；macOS 开了防火墙的，允许 `cove` 接受传入连接。
- **电脑也打不开**：运行 `cove serve --status`，看两行是不是都「运行中」；再看 `~/.cove/logs/` 里最新的日志。
- **7878 端口被占了**：`cove serve --install --addr :7879`，地址里的端口跟着换。
- **小包报没有 Node 24**：装好 Node 24 再运行一次 `cove serve --install`，或者改装带 Node 的包。用 nvm 装 Node 的，在能用到 `node` 的终端里运行。
- **网页顶上一行红字说版本对不上**：本机 Claude Code 太旧就在维护里更新 Claude Code；说 SDK 落后的，更新 Cove。
- **日志**：在 `~/.cove/logs/`，网页上 设置 › 维护 › 日志 也能看。
