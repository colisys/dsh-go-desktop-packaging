# DSH Go 桌面打包（Linux / macOS）

本仓库提供 DSH Go 的 Linux / macOS 桌面适配补丁与本地打包脚本。上游发布新 tag 后，自行拉取对应版本、应用补丁并本地构建。为避免以修改版身份公开分发衍生版本与上游品牌素材条款冲突，本仓库**不包含自动构建 workflow，也不发布二进制包**。

`patches/v2.3.0/` 保留用于构建上游 `v2.3.0`。

## 文件

- `patches/v2.3.3/`：适用于上游 `v2.3.3`，根目录的编号补丁按升序应用。
  - `010`–`020`：桌面控制与 agent-host MCP。
  - `030`–`050`：桌面启动、AppImage 启动与 Linux Fcitx5 兼容。
  - `060`–`070`：Wayland portal 桌面控制、辅助进程与打包（可选，两份一起应用）。
  - `080`：桌面 App 随包携带 `dsh-go-bridge`，本机 DSH 启动时自动注入，修复桌面原生插件胶囊/面板缺失。
  - `090`：桌面侧栏底部显示本机主机“运行中”，不再只显示配对设备在线数。
  - `100`：修正 DS Bot 安装/版本卡片在桌面端的提示，未安装与需要更新时不再显示“手机端暂不支持”。
  - `110`：修复桌面本机“打开网页版”：读取本机 DSH 的 `port`/`token`，macOS 用内嵌 WebView，Linux/Windows 无内嵌 WebView 时用系统浏览器打开。
  - `120`：第三方模型配置增加“增量系统提示（缓存友好）”开关（顶层 `systemPromptUpdate: 'in-history'`）；`llm-pi-ai` 接受该字段并映射为 `supportsMidConvoSystemMessages`，不再受 OpenAI-compatible 协议 compat gate 限制，提升前缀 KV 缓存命中。补丁不含 golden PNG 图片；如需运行该页 golden 测试，应用后在 `app/` 执行 `flutter test --update-goldens test/providers/provider_model_test.dart`。
  - `130`：Linux 桌面端和后台 agent-host 将 `DSH_HOME` 设为 `~/.dsh-go/engine`，避免与官方 Harness 共用 `~/.dsh` 时发生存储格式冲突。原目录不变，已有会话和插件不会自动迁移。
  - `140`：设置页按币种精确合计已登录账户的充值和赠送余额，沿用账户详情页的显示规则（正余额截断到分，例如 `¥42.699` 显示为 `¥42.69`）。API Key 余额的显示不变。
- `patches/v2.3.3/macos/deps-compat.patch`：可选的 macOS 第三方依赖兼容补丁，应用到 pub-cache，不应用到上游源码。
- `LICENSE` / `NOTICE`：AGPL-3.0 许可与上游归属、品牌素材限制说明。

## 本机构建方法

以下命令中的路径按实际位置替换。构建请在对应目标架构的机器上进行（上游 `build-desktop-linux.sh` 当前为 Linux x64，macOS 支持 Intel x64 / Apple Silicon arm64）。

1. 获取本仓库与上游稳定 tag：

   ```bash
   git clone https://github.com/colisys/dsh-go-desktop-packaging.git
   git clone --branch <upstream-tag> https://github.com/ccch1mneyyy/dsh-go.git dsh-go
   ```

   补丁以 `v2.3.3` 为基线；首次可直接使用 `--branch v2.3.3`，上游更新后改用新 tag。

2. 在干净的上游检出中按编号应用对应版本的补丁：

   ```bash
   patch_dir="$PWD/dsh-go-desktop-packaging/patches/v2.3.3"
   for p in "$patch_dir"/[0-9]*.patch; do
     git -C dsh-go apply --ignore-whitespace "$p" || break
   done
   ```

   不需要 Wayland 桌面控制时，跳过 `060` 和 `070`；macOS 构建也跳过这两份。

3. 准备工具链：

   - Flutter：安装所 checkout 的上游 tag 中 `.github/workflows/ci.yml` 指定的 `FLUTTER_VERSION` 对应稳定版。
   - Linux 构建依赖：

     ```bash
     sudo apt-get install -y --no-install-recommends \
       clang cmake ninja-build pkg-config libgtk-3-dev liblzma-dev \
       libayatana-appindicator3-dev libsecret-1-dev libpulse-dev \
       libstdc++-16-dev
     ```

   - macOS：安装 Xcode 命令行工具，确保 `flutter build macos` 可用。若使用较旧的 Xcode / macOS SDK 构建失败，可在首次 `flutter pub get` 之后应用依赖兼容补丁（按 `pubspec.lock` 当前解析的包版本制作，版本变化时需更新补丁）：

     ```bash
     patch -d "$HOME/.pub-cache/hosted/pub.dev" -p1 < "$PWD/dsh-go-desktop-packaging/patches/v2.3.3/macos/deps-compat.patch"
     ```

4. 执行构建（脚本会固定版本下载 Node 22 LTS，并输出到指定目录）：

   ```bash
   # Linux（x64 主机）
   cd dsh-go
   tooling/build-desktop-linux.sh --out /path/to/dist
   # 产物：dsh-go-linux-x64-<version>.AppImage（可用 --format tar 输出 tar.gz）

   # macOS（Intel 或 Apple Silicon 主机）
   cd dsh-go
   tooling/build-desktop-macos.sh --out /path/to/dist
   # 产物：dsh-go-macos-<x64|arm64>-<version>.dmg（内含 dsh_go.app 与 Applications 快捷方式）
   ```

   macOS 包未配置签名身份时为 ad-hoc 签名，首次运行若被 Gatekeeper 拦截可右键打开，或执行
   `xattr -dr com.apple.quarantine dsh_go.app`。

### Linux 手机配对防火墙

gateway 只在配对页打开或已有已配对设备时监听 TCP 端口（端口保存在 `~/.dsh-go/agents/gateway/identity.json` 的 `port`），并用 UDP 47115 做局域网发现。使用 firewalld / ufw 时需要放行该 TCP 端口和 UDP 47115，否则本机看到端口在监听、手机仍然连不上。例如 firewalld：

```bash
port=$(python3 -c "import json, os; print(json.load(open(os.path.expanduser('~/.dsh-go/agents/gateway/identity.json')))['port'])")
sudo firewall-cmd --permanent --zone=public --add-port="$port/tcp" --add-port=47115/udp
sudo firewall-cmd --reload
```

## 上游更新时

为新 tag 建立 `patches/<上游 tag>/`，按编号迁移仍需要的补丁并重新验证构建；旧版本目录保留。

## 许可证与归属

- 本仓库的脚本、`patches/<上游 tag>/` 下的源码补丁 以 **GNU AGPL v3.0（AGPL-3.0）** 发布，见 [LICENSE](LICENSE)。补丁包含上游 `ccch1mneyyy/dsh-go` 的 AGPL-3.0 代码上下文并修改其源码，属于衍生作品，因此沿用上游许可，不另选宽松许可证。
- 对应源码为上游 tag 加上本仓库中对应版本目录 `patches/<上游 tag>/` 下的源码补丁；如需对外分发构建产物，请自行履行 AGPL-3.0 的对应源码提供与署名义务，并保留上游项目与作者署名（主仓库 <https://github.com/ccch1mneyyy/dsh-go>）。
- **品牌素材不在 AGPL 范围内**：上游 `ASSETS.md` 明确 DSH Go 名称、标识（当前桌面打包图标来自上游应用图标）及吉祥物归原作者所有，仅允许为构建、测试和运行本仓库使用。本仓库仅建议自用；若要公开发布修改版或衍生版，请更换自己的名称与图标，或先取得原作者授权。
