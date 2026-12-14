# Kaze Linux 预览版

[English](#english)

适用于 Ubuntu 24.04 amd64 和 X11 桌面。上游公开仓库只包含网站、文档和技能。本目录提供独立的本地打包脚本，沿用 Kaze 0.45.0 的应用归档，使用官方 Electron 45.6.0 Linux x64 运行时。这个版本没有上游定制的 Electron 功能，无法保证所有浏览器、扩展和 Agent 功能一致。

## 构建和安装

在 Ubuntu 24.04 上以普通用户运行。需要 Python 3.11 或更新版本、curl 和 dpkg-deb。构建时会下载约 280 MiB，临时目录请预留至少 1 GiB。

```sh
python3 linux/build.py
apt-get -s install --no-install-recommends ./kaze-linux_0.45.0-1_amd64.deb
sudo apt-get install --no-remove --no-install-recommends ./kaze-linux_0.45.0-1_amd64.deb
```

先检查第二条命令输出的依赖变更。在已有桌面的机器上，若出现系统库升级或服务重启，先评估影响。安装器不会重启桌面、导入 Chrome 配置或更改默认浏览器。首次启动可跳过导入和设置默认浏览器。

从桌面应用菜单打开 Kaze，或在桌面终端中执行 `kaze-linux`。请使用普通用户。主程序安装在 `/opt/kaze-linux`，配置默认保存到 `$XDG_CONFIG_HOME/kaze-linux` 或 `~/.config/kaze-linux`。每个 Linux 账号有独立目录。多人共享同一个桌面账号时，请勿在其中使用个人登录态。

## 构建原理和限制

- 构建器按 SHA-256 校验下列两个原始压缩包。离线构建可先下载到同一目录，再执行 `python3 linux/build.py --cache /path/to/archives`。校验失败时先重新核实下载来源。
  - [Kaze-0.45.0-mac.zip](https://github.com/jackwener/Kaze/releases/tag/v0.45.0)
  - [electron-v45.6.0-linux-x64.zip](https://github.com/electron/electron/releases/tag/v45.6.0)
- 保留 `app.asar` 原始内容，使用上游包内附带的 Linux x64 tree-sitter 原生绑定替换优先加载的 macOS 绑定。安装包还包含桌面入口、图标和一个限定在系统安装路径的 AppArmor 配置，以便 Chromium 在 Ubuntu 24.04 启用用户命名空间沙箱。
- 安装包没有自动更新。更新前须核对新的归档布局、运行时版本和校验值，并重新测试。上游对浏览器内核的定制、跨浏览器数据导入、密钥存储、外部 Agent 接入及真实模型调用都需要另行验证。请先用测试账号。仓库和 CI 均不分发生成的安装包。
- 卸载使用 `sudo apt-get purge kaze-linux`，用户配置和网页数据保留。

## 测试

在隔离桌面上安装 `xvfb xauth xdotool dbus-x11`，然后运行以下命令。测试用临时目录启动两个连续的浏览器进程，检查 X11 窗口、回环地址页面中的 JavaScript 和重启后的 localStorage。无需账号和 API 密钥。

```sh
dbus-run-session -- xvfb-run -a python3 linux/smoke.py
```

## English

This community preview targets Ubuntu 24.04 amd64 with an X11 desktop. The public upstream repository contains the website, documentation and skills. The builder combines the unchanged Kaze 0.45.0 application archive with upstream Electron 45.6.0 for Linux. It selects the bundled Linux x64 tree-sitter binding. Kaze's custom Electron features may differ.

Run the following from the repository root as a regular user with Python 3.11+, curl and dpkg-deb. Review the simulated dependency changes before installing.

```sh
python3 linux/build.py
apt-get -s install --no-install-recommends ./kaze-linux_0.45.0-1_amd64.deb
sudo apt-get install --no-remove --no-install-recommends ./kaze-linux_0.45.0-1_amd64.deb
kaze-linux
```

For an offline build, pass `--cache /path/to/archives` with both original zip files listed above. The builder checks both SHA-256 digests. The package installs a desktop entry and scopes its AppArmor user namespace permission to `/opt/kaze-linux/kaze` for Chromium sandboxing. Profiles default to `~/.config/kaze-linux` and respect `XDG_CONFIG_HOME`. Purging the package with `sudo apt-get purge kaze-linux` leaves the profile intact.

Updates require a manual rebuild. Use a test profile until you have verified key storage, imports, model access and extensions for your environment. CI runs the local page smoke test and removes the package without uploading binaries.
