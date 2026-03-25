# Obsidian LLM Plugin 配置 Codex (OpenAI)

插件地址：[hardbyte/obsidian-llm-plugin](https://github.com/hardbyte/obsidian-llm-plugin)

## 原理

插件不直接处理 API Key，而是调用本机已安装的 CLI 工具（`codex`、`claude` 等）。因此需要先在本机安装并登录对应 CLI，再让插件找到它。

---

## macOS 配置

### 安装 Codex CLI

```bash
npm install -g @openai/codex
```

### 登录（ChatGPT Plus 账号，无需 API Key）

```bash
/opt/homebrew/bin/node ~/.npm-global/bin/codex
```

首次运行选择 **"Sign in with ChatGPT"**，浏览器完成授权后凭证保存至 `~/.codex/auth.json`。

### 创建包装脚本

Obsidian 作为 GUI 应用启动时不继承终端 PATH，且 codex 在非 TTY 环境下无法直接运行，需要用包装脚本解决：

```bash
cat > /opt/homebrew/bin/codex-wrapper.sh << 'EOF'
#!/bin/bash
export PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"
export HOME="/Users/<your-username>"
export npm_config_prefix="/Users/<your-username>/.npm-global"
exec /opt/homebrew/bin/node /Users/<your-username>/.npm-global/bin/codex exec --skip-git-repo-check "$@"
EOF
chmod +x /opt/homebrew/bin/codex-wrapper.sh
```

关键参数说明：
- `exec` — 非交互模式运行，解决"stdin is not a terminal"问题
- `--skip-git-repo-check` — 跳过 git 仓库检查，允许在任意目录使用

### Obsidian 插件设置

进入 设置 → 第三方插件 → LLM Integration → Codex (OpenAI)：

| 设置项 | 值 |
|---|---|
| Enabled | 开启 |
| Custom Command | `/opt/homebrew/bin/codex-wrapper.sh` |
| Use ACP Mode | **关闭** |

### 常见报错（macOS）

| 报错 | 原因 | 解决 |
|---|---|---|
| `npx: command not found` | Obsidian 找不到 npx | 用包装脚本设置完整 PATH |
| `env: node: No such file or directory` | Obsidian 找不到 node | 包装脚本中指定 node 完整路径 |
| `stdin is not a terminal` | codex 需要 TTY | 使用 `exec` 子命令 |
| `Authentication failed` | 未登录或 HOME 路径错误 | 包装脚本中 `export HOME` 显式指定 |
| `Not inside a trusted directory` | codex 要求 git 仓库 | 添加 `--skip-git-repo-check` |

---

## Windows 配置

Windows 下的核心差异：插件的 Custom Command 字段不支持整行 shell 命令，只能填单个可执行文件路径，因此需要制作一个独立的 launcher `.exe`。

### 1. 安装 Node.js

```powershell
winget install --id OpenJS.NodeJS.LTS --exact --accept-package-agreements --accept-source-agreements
```

> 不要依赖商店版 `codex.exe`，插件无法稳定调用。

### 2. 安装 npm 版 Codex CLI

```powershell
npm install -g @openai/codex
```

安装后关键路径：

- Node：`C:\Program Files\nodejs\node.exe`
- Codex 脚本：`C:\Users\<用户名>\AppData\Roaming\npm\node_modules\@openai\codex\bin\codex.js`

### 3. 登录

确认凭证文件存在即为已登录：

```
C:\Users\<用户名>\.codex\auth.json
```

如不存在，在命令提示符运行 `codex`，选择 **"Sign in with ChatGPT"** 完成登录。

### 4. 制作 Launcher（C# 编译为 exe）

由于插件的 `spawn()` 对 `.cmd` 批处理脚本兼容性差（报 `spawn EINVAL`），需要编译一个 `.exe` 作为启动器。

启动器源码（`obsidian-codex-launcher.cs`）核心逻辑：
- 显式设置 `HOME` / `USERPROFILE` 为用户目录
- 通过 `node.exe` 直接运行 `codex.js`
- 自动附加 `exec --skip-git-repo-check`
- 使用 `--output-last-message` 只提取最终回复
- 强制 UTF-8 输出，防止中文乱码

编译后放置路径示例：`D:\<your-path>\obsidian-codex-launcher.exe`

### 5. Obsidian 插件设置

| 设置项 | 值 |
|---|---|
| Enabled | 开启 |
| Custom Command | `D:\<your-path>\obsidian-codex-launcher.exe` |
| Use ACP Mode | **关闭** |

### 验证是否正常

在 Obsidian 中提问：`请只回答：你当前使用的模型名称`

正常应返回类似 `gpt-4o` 的模型名。如回复中文乱码，改问英文或检查启动器 UTF-8 设置。

### 常见报错（Windows）

| 报错 | 原因 | 解决 |
|---|---|---|
| `spawn EINVAL` | Custom Command 填了 `.cmd` 批处理 | 改用编译好的 `.exe` 启动器 |
| `Failed to start codex` | 使用了商店版 codex.exe 路径 | 改用 npm 安装版，通过 node.exe 调用 |
| `spawn "C:\Program ENOENT` | Custom Command 填了带参数的整行命令 | 只填单个可执行文件路径 |
| 没报错但收不到回复 | codex exec 输出了大量日志，插件拿不到纯净结果 | 启动器截取最终消息后再返回 |
| 中文乱码 | Windows 控制台编码与插件读取编码不一致 | 启动器强制设置 UTF-8 输出 |
