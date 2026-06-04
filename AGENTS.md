# AGENTS.md

## Cursor Cloud specific instructions

### 项目概览

本仓库是一个 **Vue 2 + Vue CLI 3** 单页应用脚手架（无后端、无数据库、无 Docker）。唯一需要运行的服务是前端开发服务器。

### 依赖与包管理

- 使用 **Yarn**（存在 `yarn.lock`）。
- 在仓库根目录执行 `yarn install` 安装依赖。

### Node.js 与 OpenSSL（重要）

当前环境默认 **Node 22**。Vue CLI 3 自带的 **webpack 4** 在 Node 17+ 上会因 OpenSSL 3 报错（`ERR_OSSL_EVP_UNSUPPORTED`）。

在运行 `yarn serve` 或 `yarn build` 之前，请设置：

```bash
export NODE_OPTIONS=--openssl-legacy-provider
```

`yarn lint` 通常不需要该变量。

### 常用命令（仓库根目录）

| 任务 | 命令 |
|------|------|
| 安装依赖 | `yarn install` |
| 开发服务器 | `export NODE_OPTIONS=--openssl-legacy-provider && yarn serve`（默认 http://localhost:8080） |
| 自定义端口 | `export NODE_OPTIONS=--openssl-legacy-provider && PORT=3000 yarn dev` |
| Lint | `yarn lint` |
| 生产构建 | `export NODE_OPTIONS=--openssl-legacy-provider && yarn build`（输出到 `dist/`） |

### 测试

仓库中 **没有** 配置的单元测试或 E2E 脚本（`package.json` 无 `test` 脚本）。

### 长期运行 dev server

使用 tmux 启动开发服务器，避免阻塞 shell，例如：

```bash
SESSION_NAME="vue-dev-server"
tmux -f /exec-daemon/tmux.portal.conf new-session -d -s "$SESSION_NAME" -c /workspace -- bash -l
tmux -f /exec-daemon/tmux.portal.conf send-keys -t "$SESSION_NAME:0.0" 'export NODE_OPTIONS=--openssl-legacy-provider && cd /workspace && yarn serve' C-m
```

### 验证应用是否正常

浏览器访问 http://localhost:8080/ ，应看到 Vue 标志和标题 **「Welcome to Your Vue.js App」** 以及 CLI 插件 / 链接列表。
