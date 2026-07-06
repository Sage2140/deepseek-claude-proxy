# DeepSeek-Claude-Proxy Mac 从零完整部署教程

让 Claude Code CLI 通过本地代理转发调用 DeepSeek 大模型，全新 Mac 无任何前置环境也可一步到位安装。

## 环境依赖清单

1. Homebrew — Mac 软件包管理器
2. Node.js / npm — 用于安装 Claude CLI 客户端
3. uv — Python 运行工具，代理项目核心依赖
4. Claude Code CLI — 命令行客户端
5. DeepSeek 官网 API Key（`sk-` 开头密钥）

---

## 一、全新 Mac 前置环境安装（首次部署必做）

### 1. 安装 Homebrew

打开终端，整条复制执行：

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

安装结束后，终端会输出两行环境配置命令，复制执行完成 brew 初始化。

### 2. 安装 Node.js

```bash
brew install node
```

验证安装成功：

```bash
node -v
npm -v
```

输出版本号即正常。

### 3. 安装 uv（Python 专用工具）

```bash
brew install uv
```

### 4. 全局安装 Claude Code CLI

```bash
npm install -g @anthropic-ai/claude
```

验证客户端是否安装成功：

```bash
claude --version
```

---

## 二、代理项目部署

1. 下载 `deepseek-claude-proxy` 项目源码压缩包，解压后放入文稿目录，固定路径：

   ```
   ~/Documents/deepseek-claude-proxy
   ```

2. 终端进入项目文件夹

   ```bash
   cd ~/Documents/deepseek-claude-proxy
   ```

3. 本地安装项目全部依赖（仅首次运行）

   ```bash
   uv pip install -e .
   ```

---

## 三、配置 DeepSeek API 密钥（关键，格式不能出错）

1. 前往 DeepSeek 官网注册账号，进入 API 管理页面生成 API Key（`sk-` 开头长字符串）并进行充值（正常10元左右就可以支持一段时间的使用）

2. 终端执行创建配置文件，替换下方密钥为你自己的完整密钥：

   ```bash
   cat > .env << EOF
   PORT=8082
   DEEPSEEK_API_KEY=sk-替换成你的完整密钥
   MODEL=deepseek/deepseek-chat
   EOF
   ```

   > ⚠️ 重要：模型名称必须带 `deepseek/` 厂商前缀，只写 `deepseek-chat` 会启动代理校验报错

3. 校验配置是否写入成功

   ```bash
   cat .env
   ```

---

## 四、配置永久一键快捷命令（一次配置，永久生效）

1. 打开终端系统配置文件

   ```bash
   nano ~/.zshrc
   ```

2. 光标拉到文件最底部，粘贴两段别名代码

   ```bash
   # 一键启动 DeepSeek 代理转发服务
   alias proxy-deepseek="cd ~/Documents/deepseek-claude-proxy && uv run free-claude-code proxy --port 8082"

   # 一键启动 Claude，自动绑定本地代理地址，无需重复配置环境变量
   alias cc="ANTHROPIC_AUTH_TOKEN=freecc ANTHROPIC_BASE_URL=http://localhost:8082 claude"
   ```

3. 保存退出 nano 编辑器
   - 按下 `Ctrl + O`，直接回车确认保存文件
   - 按下 `Ctrl + X` 退出编辑器，回到终端命令行

4. 刷新配置，快捷命令立即生效

   ```bash
   source ~/.zshrc
   ```

---

## 五、日常使用完整流程（每次开机操作）

### 窗口 1：代理服务终端（必须全程打开，不可关闭）

新开终端输入一键命令启动代理：

```bash
proxy-deepseek
```

终端输出日志 `Proxy running on http://127.0.0.1:8082` 代表启动成功，最小化窗口挂后台运行。

### 窗口 2：Claude 聊天终端（可随时关闭）

新建空白终端，仅输入两个字母即可进入对话界面：

```bash
cc
```

输入提问，即可调用 DeepSeek 模型返回回答。

---

## 六、电脑关机重启后复用步骤

1. 打开终端执行 `proxy-deepseek`，启动常驻代理窗口并保持打开
2. 新建终端输入 `cc` 直接使用 Claude，无需重复配置密钥、环境变量

---

## 七、常见报错排查

| # | 报错信息 | 解决方法 |
|---|---------|---------|
| 1 | `Model must be prefixed with provider type` | 修改 `.env` 内 `MODEL` 字段为 `deepseek/deepseek-chat` |
| 2 | Claude 发送消息返回 `401 Authentication Failed` | 检查 API Key 是否完整无多余空格，前往 DeepSeek 后台重新生成密钥替换 |
| 3 | `API returned empty or malformed response` | 禁止使用手写简易 proxy 脚本，统一使用项目自带 `free-claude-code proxy` 启动代理 |
| 4 | `command not found: proxy-deepseek` / `cc` | 执行 `source ~/.zshrc` 刷新终端别名配置 |
| 5 | `No module named cli.__main__` | 放弃 `python -m cli` 启动方式，固定使用 `proxy-deepseek` 一键命令 |

---

## 重要使用规则

1. 代理终端一旦关闭，转发服务断开，Claude 将无法发起模型请求
2. 环境、别名配置仅需操作一次，重启电脑永久保留
3. 双终端分工：代理窗口常驻后台，cc 聊天窗口用完可直接关闭


