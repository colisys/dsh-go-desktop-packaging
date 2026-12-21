# DSH Go 桌面打包（Linux / macOS）

本仓库提供 DSH Go 的 Linux / macOS 桌面适配补丁与本地打包脚本。上游发布新 tag 后，自行拉取对应版本、应用补丁并本地构建。为避免以修改版身份公开分发衍生版本与上游品牌素材条款冲突，本仓库**不包含自动构建 workflow，也不发布二进制包**。

## 文件

- `patches/desktop.patch`：以上游 `v2.2.0` 为基线的桌面适配补丁（二进制安全，含图标 PNG 与脚本可执行位），覆盖 Linux/macOS Flutter 宿主、桌面通道适配与打包脚本。上游后续 tag 若改动相关文件，补丁可能需要适配。
- `patches/macos-deps-compat.patch`：macOS 第三方依赖（pub-cache）的本地兼容补丁，与 Linux 补丁分开维护，用于本机 Xcode / macOS SDK 较旧时完成构建，不修改上游源码。
- `LICENSE` / `NOTICE`：AGPL-3.0 许可与上游归属、品牌素材限制说明。

## 本机构建方法

以下命令中的路径按实际位置替换。构建请在对应目标架构的机器上进行（Linux x64 / arm64、macOS Intel / Apple Silicon 各自由对应架构宿主构建）。

1. 获取本仓库与上游稳定 tag：

   ```bash
   git clone https://github.com/colisys/dsh-go-desktop-packaging.git
   git clone --branch <upstream-tag> https://github.com/ccch1mneyyy/dsh-go.git dsh-go
   ```

   补丁以 `v2.2.0` 为基线；首次可直接使用 `--branch v2.2.0`，上游更新后改用新 tag。

2. 应用补丁（上游更新 tag 后重复此步；若冲突需先 rebase/更新 `patches/desktop.patch`）：

   ```bash
   git -C dsh-go apply --3way "$PWD/dsh-go-desktop-packaging/patches/desktop.patch"
   ```

3. 准备工具链：

   - Flutter：安装所 checkout 的上游 tag 中 `.github/workflows/ci.yml` 指定的 `FLUTTER_VERSION` 对应稳定版。
   - Linux 构建依赖：

     ```bash
     sudo apt-get install -y --no-install-recommends \
       clang cmake ninja-build pkg-config libgtk-3-dev liblzma-dev \
       libayatana-appindicator3-dev libsecret-1-dev libpulse-dev \
       libstdc++-16-dev
     ```

   - macOS：安装 Xcode 命令行工具，确保 `flutter build macos` 可用。构建脚本会检查 macOS 版本，目前仅验证到 `14.8.9`，更高版本会标记为未验证并给出警告。若使用较旧的 Xcode / macOS SDK 构建失败，可在首次 `flutter pub get` 之后应用依赖兼容补丁（按 `pubspec.lock` 当前解析的包版本制作，版本变化时需更新补丁）：

     ```bash
     patch -d "$HOME/.pub-cache/hosted/pub.dev" -p1 < "$PWD/dsh-go-desktop-packaging/patches/macos-deps-compat.patch"
     ```

4. 执行构建（脚本会固定版本下载 Node 22 LTS，并输出到指定目录）：

   ```bash
   # Linux（x64 或 arm64 主机）
   cd dsh-go
   tooling/build-linux.sh --out /path/to/dist
   # 产物：dsh-go-linux-<x64|arm64>-<version>.AppImage

   # macOS（Intel 或 Apple Silicon 主机）
   cd dsh-go
   tooling/build-macos.sh --out /path/to/dist
   # 产物：dsh-go-macos-<x64|arm64>-<version>.dmg（内含 dsh_go.app 与 Applications 快捷方式）
   ```

   macOS 包为 ad-hoc 签名，首次运行若被 Gatekeeper 拦截可右键打开，或执行
   `xattr -dr com.apple.quarantine dsh_go.app`。

### Linux 手机配对防火墙

gateway 只在配对页打开或已有已配对设备时监听 TCP 端口（端口保存在 `~/.dsh-go/agents/gateway/identity.json` 的 `port`），并用 UDP 47115 做局域网发现。使用 firewalld / ufw 时需要放行该 TCP 端口和 UDP 47115，否则本机看到端口在监听、手机仍然连不上。例如 firewalld：

```bash
port=$(python3 -c "import json, os; print(json.load(open(os.path.expanduser('~/.dsh-go/agents/gateway/identity.json')))['port'])")
sudo firewall-cmd --permanent --zone=public --add-port="$port/tcp" --add-port=47115/udp
sudo firewall-cmd --reload
```

## 上游更新时

拉取新 tag 后重新应用 `patches/desktop.patch` 并本地构建。若 `git apply --3way` 冲突，说明补丁需要适配上游改动；调整补丁后重新验证构建。本仓库不会自动发布任何产物。

## 许可证与归属

- 本仓库的脚本与 `patches/desktop.patch` 以 **GNU AGPL v3.0（AGPL-3.0）** 发布，见 [LICENSE](LICENSE)。补丁包含上游 `ccch1mneyyy/dsh-go` 的 AGPL-3.0 代码上下文并修改其源码，属于衍生作品，因此沿用上游许可，不另选宽松许可证。
- 对应源码为上游 tag 加上本仓库的 `patches/desktop.patch`；如需对外分发构建产物，请自行履行 AGPL-3.0 的对应源码提供与署名义务，并保留上游项目与作者署名（主仓库 <https://github.com/ccch1mneyyy/dsh-go>）。
- **品牌素材不在 AGPL 范围内**：上游 `ASSETS.md` 明确 DSH Go 名称、标识（当前桌面打包图标来自上游应用图标）及吉祥物归原作者所有，仅允许为构建、测试和运行本仓库使用。本仓库仅建议自用；若要公开发布修改版或衍生版，请更换自己的名称与图标，或先取得原作者授权。
