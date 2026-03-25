# Obsidian LLM Plugin 配置 Codex (OpenAI)

插件地址：[hardbyte/obsidian-llm-plugin](https://github.com/hardbyte/obsidian-llm-plugin)

## 原理

插件不直接处理 API Key，而是调用本机已安装的 CLI 工具（`codex`、`claude` 等）。因此需要先在本机安装并登录对应 CLI，再让插件找到它。

---

## 安装 Codex CLI

```bash
npm install -g @openai/codex
```

## 登录（ChatGPT Plus 账号，无需 API Key）

```bash
/opt/homebrew/bin/node ~/.npm-global/bin/codex
```

首次运行选择 **"Sign in with ChatGPT"**，浏览器完成授权后凭证保存至 `~/.codex/auth.json`。

---

## 创建包装脚本

Obsidian 作为 GUI 应用启动时不继承终端 PATH，且 codex 在非 TTY 环境下无法直接运行，需要用包装脚本解决：

```bash
cat > /opt/homebrew/bin/codex-wrapper.sh << 'EOF'
#!/bin/bash
export PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"
export HOME="/Users/zhanghui"
export npm_config_prefix="/Users/zhanghui/.npm-global"
exec /opt/homebrew/bin/node /Users/zhanghui/.npm-global/bin/codex exec --skip-git-repo-check "$@"
EOF
chmod +x /opt/homebrew/bin/codex-wrapper.sh
```

关键参数说明：
- `exec` — 非交互模式运行，解决"stdin is not a terminal"问题
- `--skip-git-repo-check` — 跳过 git 仓库检查，允许在任意目录使用

---

## Obsidian 插件设置

进入 设置 → 第三方插件 → LLM Integration → Codex (OpenAI)：

| 设置项 | 值 |
|---|---|
| Enabled | 开启 |
| Custom Command | `/opt/homebrew/bin/codex-wrapper.sh` |
| Use ACP Mode | **关闭** |

---

## 常见报错

| 报错 | 原因 | 解决 |
|---|---|---|
| `npx: command not found` | Obsidian 找不到 npx | 用包装脚本设置完整 PATH |
| `env: node: No such file or directory` | Obsidian 找不到 node | 包装脚本中指定 node 完整路径 |
| `stdin is not a terminal` | codex 需要 TTY | 使用 `exec` 子命令 |
| `Authentication failed` | 未登录或 HOME 路径错误 | 包装脚本中 `export HOME` 显式指定 |
| `Not inside a trusted directory` | codex 要求 git 仓库 | 添加 `--skip-git-repo-check` |
