问题系统版本： macOS 15+
#### 问题：
###### 1. 本地launchd启动的服务，主动访问局域网其他机器服务(第二台服务器)，默认会被拦截。
    1. 一般可通过登录本机，设置-> 隐私与安全性->本地网络，找到应用列表，把开关打开即可。
![](_images/Pasted%20image%2020261229201237.png)
**例外：**
###### 2. 如果launchd启动执行的是二进制执行文件直接执行(不是App，也不用zsh,python等来执行)，那么本地网络开关将无法打开(打开了还没关闭，点击开关依然弹回变为关)

**解决办法：**

    用“包装壳”(自己创建一个App来包装)绕过 macOS 15 对纯命令行二进制文件的权限Bug。我们只需要把 `launchd` 启动的纯二进制文件“套”进一个带正规 `Bundle ID` 的极简 `.app` 空壳里（或者通过已授权的终端/Shell包装），macOS 15 就会把它当成正常 App，**本地网络开关再也不会弹回**
#### 第 1 步：创建一个极简的 `.app` 空壳（赋予合法身份）

打开 **iTerm**，执行以下命令创建一个只包含软链接和身份声明的 `.app` 文件夹（假设你是 Apple Silicon 芯片，路径为 `/opt/homebrew`：
```sh
# 1. 创建标准 macOS App 目录结构
mkdir -p ~/Applications/GrafanaLauncher.app/Contents/MacOS

# 2. 写入基础身份声明文件 Info.plist
cat << 'EOF' > ~/Applications/GrafanaLauncher.app/Contents/Info.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://apple.com">
<plist version="1.0">
<dict>
    <key>CFBundleIdentifier</key>
    <string>com.local.grafana.launcher</string>
    <key>CFBundleName</key>
    <string>GrafanaLauncher</string>
    <key>CFBundleExecutable</key>
    <string>grafana</string>
    <key>CFBundlePackageType</key>
    <string>APPL</string>
    <key>LSBackgroundOnly</key>
    <true/>
</dict>
</plist>
EOF

# 3. 将真实的 grafana 二进制文件复制进去(不能用软链，软链下面执行签名会失败)
cp ~/opt/monitoring/grafana-13.4.1/bin/grafana ~/Applications/GrafanaLauncher.app/Contents/MacOS/

# 4. 给这个.app壳，赋予可执行权限，并做一次本地签名(不支持软链)，
chmod +x ~/Applications/GrafanaLauncher.app/Contents/MacOS/grafana
codesign --force --deep --sign - ~/Applications/GrafanaLauncher.app

# 苹果的代码签名工具 `codesign` 明确禁止 `.app` 的主可执行文件（`CFBundleExecutable`）使用软链接，它必须是目录里的真实常规文件。
```

#### 第 2 步：更新你的 `com.jalife.grafana` 配置文件

将你原来的 `.plist` 文件中的 `<key>ProgramArguments</key>` 第一行替换为 `.app` 里的真实可执行文件路径（其他 `--homepath`、`--config` 和日志路径保持完全不变）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://apple.com">
<plist version="1.0">
<dict>
  <key>Label</key><string>com.jalife.grafana</string>
  <key>ProgramArguments</key><array>
    <string>/Users/qinxike/Applications/GrafanaLauncher.app/Contents/MacOS/grafana</string>
    <string>server</string>
    <string>--homepath=/Users/qinxike/opt/monitoring/grafana-13.4.1</string>
    <string>--config=/Users/qinxike/opt/monitoring/grafana-13.4.1/conf/grafana.ini</string>
  </array>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
  <key>StandardOutPath</key><string>/Users/qinxike/data/monitoring/logs/grafana.out.log</string>
  <key>StandardErrorPath</key><string>/Users/qinxike/data/monitoring/logs/grafana.err.log</string>
</dict>
</plist>

```

#### 第 3 步：重新加载 `launchd` 服务
选停止服务，再编辑再加载服务
先卸载旧服务，再启用并加载新配置（把下面的 `.plist` 路径替换为你实际存放 `com.jalife.grafana.plist` 的路径）
```sh
launchctl disable gui/$(id -u)/com.jalife.grafana
launchctl bootout gui/$(id -u)/com.jalife.grafana
launchctl enable gui/$(id -u)/com.jalife.grafana
# bootstrap一定是接文件路径，而不是服务名，中间空格分隔
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.jalife.grafana.plist
launchctl list ｜ grep grafana
```

#### 第 3 步：把新grafana程序的本地网络权限开关打开
远程桌面登录35，依次找到(设置-> 隐私与安全->本地网络)，把开关打开。


#### 第 4 步：连接测试
![](_images/Pasted%20image%2020261229202749.png)



