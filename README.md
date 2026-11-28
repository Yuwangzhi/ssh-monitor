# SSH Monitor

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

通过本机现有 `~/.ssh/config` 监控 Linux 服务器的原生 macOS 菜单栏应用。

- 状态栏仅显示一个简洁的服务器图标（为避免录屏或共享屏幕暴露服务器信息，菜单栏、弹窗标题与悬停提示均不显示主机别名）。
- 点击图标可查看 SSH 连接状态、CPU、系统内存（已用 / 总量），以及每张 NVIDIA GPU 的利用率、显存（已用 / 总量）与温度；无 NVIDIA GPU 时 CPU、内存和 SSH 状态仍正常显示。
- 当前定位为**单主机轻量监控**，可在「设置」中随时切换监控的 SSH 别名。

## 安装与使用

需要 **macOS 14+** 与 Apple Command Line Tools（含 Swift 工具链，`xcode-select --install`）；远端服务器需支持 Linux `/proc`（GPU 指标需已安装 `nvidia-smi`）。

1. 在 Mac 的 `~/.ssh/config` 中配置可免交互登录的主机别名，例如：

   ```sshconfig
   Host my-server
     HostName <your-hostname-or-ip>
     User <your-user>
     IdentityFile ~/.ssh/id_ed25519
   ```

   运行 `ssh -o BatchMode=yes my-server true` 确认密钥登录和主机密钥校验均已就绪（`my-server` 仅作示例，仓库不预设任何服务器）。

2. 克隆仓库、运行测试并构建安装：

   ```bash
   git clone https://github.com/Yuwangzhi/ssh-monitor.git
   cd ssh-monitor
   ./scripts/swift-tool.sh test
   ./scripts/build.sh --install
   ```

   应用会安装到 `~/Applications/SSH Monitor.app`，并注册登录自启项 `~/Library/LaunchAgents/app.sshmonitor.menubar.plist`。

3. 点击菜单栏中的服务器图标，在「设置」中填写自己的 SSH 别名并保存。默认每 2 秒采集一次；上一次采集未完成时自动跳过下一次，避免连接重叠。

4. 悬停状态栏可快速查看 CPU 与内存概要；点击面板里的「刷新」可立即采集，「连接 SSH」会通过系统默认终端打开 `ssh` 会话；点击面板外部或按 `Esc` 收起。

## 隐私与故障排查

连接失败或超时时，面板会显示错误状态并保留上次成功的数据与时间。可在终端直接运行探针查看详细输出：

```bash
~/Applications/'SSH Monitor.app'/Contents/MacOS/SSHMonitor --probe my-server
```

- 复用本机既有的 `~/.ssh/config`、密钥和 `known_hosts`，并强制主机密钥校验。
- 仅在 `UserDefaults` 保存 SSH 别名和刷新间隔；远端采集命令全为只读，不上传任何遥测数据。
- 弹窗内的错误提示会隐藏具体主机地址，详细错误信息仅在手动运行 `--probe` 时输出到本机终端。

## 卸载

先在面板中点击电源按钮退出应用，再运行：

```bash
launchctl bootout "gui/$(id -u)/app.sshmonitor.menubar"
rm -f ~/Library/LaunchAgents/app.sshmonitor.menubar.plist
rm -rf ~/Applications/'SSH Monitor.app'
```

[MIT License](LICENSE)。
