# 太宰治实时对话系统

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

一个基于 Next.js 和 Socket.IO 的实时交互对话系统，完美模拟《文豪野犬》中太宰治的人格特征，提供沉浸式的 AI 对话体验。

[功能特性](#-功能特性) • [快速开始](#-快速开始) • [技术架构](#-技术架构) • [使用说明](#-使用说明) • [部署指南](#-部署指南)

</div>

---

## 📖 项目简介

太宰治实时对话系统是一个现代化的 Web 应用，通过 DeepSeek AI 实现了与动漫角色《文豪野犬》中的太宰治（武装侦探社版本）进行实时对话的能力。系统具备：

- 🤖 **智能对话**：基于 DeepSeek AI 的自然语言处理能力
- 💬 **实时通信**：使用 Socket.IO 实现毫秒级响应
- 🎭 **角色扮演**：完美还原太宰治的性格特征和对话风格
- 🖼️ **头像定制**：支持上传和自定义用户及 AI 角色头像
- 📱 **响应式设计**：完美适配桌面和移动设备

### 角色设定

本项目模拟的是《文豪野犬》中**武装侦探社版本**的太宰治，主要特征包括：

- **年龄**：22岁
- **身份**：武装侦探社成员、前港口黑手党干部
- **异能**：人间失格（能够无效化其他人的异能）
- **性格**：外表阳光开朗、内心深不可测
- **称号**："殉情达人"，对各种自杀方法如数家珍
- **经典口头禅**：经常说"国木田君~"、"中也~"等

---

## ✨ 功能特性

### 💬 实时对话系统

| 特性 | 说明 |
|------|------|
| **Socket.IO 通信** | 基于 WebSocket 的高效双向通信，确保实时响应 |
| **DeepSeek AI 集成** | 使用 `deepseek-chat` 模型提供智能对话能力 |
| **多轮对话支持** | 保存完整对话历史，上下文连贯流畅 |
| **自动重连机制** | 网络断开后自动尝试重连（最多10次） |
| **加载状态提示** | 发送消息时显示加载动画，提升用户体验 |

### 🖼️ 头像自定义系统

| 功能 | 详情 |
|------|------|
| **支持的格式** | JPG、PNG、WebP |
| **文件大小限制** | 最大 10MB |
| **裁剪尺寸** | 200x200 像素圆形头像 |
| **拖拽调整** | 支持鼠标拖拽调整图片位置 |
| **缩放功能** | 0.5x - 2x 范围内的平滑缩放 |
| **旋转功能** | 支持 90° 顺时针/逆时针旋转 |
| **实时预览** | 所见即所得的裁剪预览 |
| **高质量输出** | 使用高质量图像渲染和插值算法 |

### 📱 用户界面

- **现代化设计**：基于 shadcn/ui 组件库的精美界面
- **响应式布局**：完美适配桌面、平板和移动设备
- **自动滚动**：多轮对话时自动滚动到最新消息
- **自定义滚动条**：8px 宽度的平滑滚动条，视觉体验更佳
- **主题支持**：支持亮色/暗色主题切换
- **触控友好**：完全支持触摸操作（拖拽、缩放、旋转）
- **状态指示**：实时显示在线/离线状态，清晰直观

---

## 🏗️ 技术架构

### 前端技术栈

```
┌─────────────────────────────────────────────────┐
│                    前端层                         │
├─────────────────────────────────────────────────┤
│  Next.js 16      TypeScript 5    Tailwind CSS 4 │
│  App Router      shadcn/ui       Lucide React   │
│  Socket.IO Client  React Hooks  Framer Motion  │
└─────────────────────────────────────────────────┘
```

**核心技术**：

- **Next.js 16 + App Router**：现代化的 React 框架，提供服务端渲染、路由和 API 路由
- **TypeScript 5**：类型安全开发，减少运行时错误
- **Tailwind CSS 4**：原子化 CSS 框架，快速构建响应式界面
- **shadcn/ui**：高质量的 UI 组件库，基于 Radix UI 构建
- **socket.io-client**：WebSocket 客户端，实现实时双向通信
- **Lucide React**：美观且一致的图标库
- **Framer Motion**：生产级的动画库，提供流畅的交互体验

### 后端技术栈

```
┌─────────────────────────────────────────────────┐
│                    后端层                         │
├─────────────────────────────────────────────────┤
│        Node.js + Socket.IO Server                │
│  WebSocket服务    DeepSeek API    对话管理       │
└─────────────────────────────────────────────────┘
```

**核心技术**：

- **Socket.IO**：WebSocket 服务端，处理实时通信
- **DeepSeek API**：AI 对话服务，使用 `deepseek-chat` 模型
- **独立微服务**：在端口 3003 上独立运行
- **对话历史管理**：为每个会话维护独立的对话上下文

### 核心组件

```
src/
├── app/
│   └── page.tsx                 # 主页面
├── components/
│   ├── chat-interface.tsx       # 主对话界面组件 ⭐
│   ├── avatar-cropper.tsx       # 头像裁剪组件 ⭐
│   └── ui/                      # shadcn/ui 基础组件
└── lib/                         # 工具函数和配置

mini-services/
└── dazai-chat-service/
    ├── index.ts                 # WebSocket 聊天服务 ⭐
    ├── package.json
    └── .env                    # 环境变量配置
```

---

## 🚀 快速开始

### 前置要求

确保你的系统已安装以下软件：

- **Node.js** >= 18.0.0
- **Bun** >= 1.0.0（推荐使用 Bun 作为包管理器）
- **Git**

### 安装步骤

#### 1. 克隆项目

```bash
git clone <repository-url>
cd <project-directory>
```

#### 2. 安装依赖

```bash
# 安装主项目依赖
bun install

# 安装微服务依赖
cd mini-services/dazai-chat-service
bun install
cd ../..
```

#### 3. 配置环境变量

**配置主项目**：

```bash
# 复制环境变量示例文件
cp .env.example .env

# 编辑 .env 文件
vim .env  # 或使用你喜欢的编辑器
```

在 `.env` 文件中填入你的 DeepSeek API Key：

```bash
DEEPSEEK_API_KEY=your_deepseek_api_key_here
DEEPSEEK_API_URL=https://api.deepseek.com/v1/chat/completions
```

**配置微服务**：

```bash
cd mini-services/dazai-chat-service

# 复制环境变量示例文件
cp .env.example .env

# 编辑 .env 文件
vim .env
```

在 `.env` 文件中填入：

```bash
DEEPSEEK_API_KEY=your_deepseek_api_key_here
DEEPSEEK_API_URL=https://api.deepseek.com/v1/chat/completions
PORT=3003
```

#### 4. 启动服务

**启动前端服务**（端口 3000）：

```bash
# 回到项目根目录
cd /home/z/my-project

# 前端服务会自动启动（由系统管理）
# 访问 http://localhost:3000 查看应用
```

**启动 WebSocket 微服务**（端口 3003）：

```bash
cd mini-services/dazai-chat-service

# 启动服务
bun run dev

# 或者使用后台运行
nohup bun --hot index.ts > dazai-chat-service.log 2>&1 &
```

#### 5. 验证运行状态

```bash
# 检查前端服务
curl http://localhost:3000

# 检查 WebSocket 服务
curl http://localhost:3003

# 查看 WebSocket 服务日志
tail -f mini-services/dazai-chat-service/dazai-chat-service.log
```

---

## 📝 使用说明

### 对话功能使用

1. **开始对话**
   - 打开浏览器访问 `http://localhost:3000`
   - 等待连接状态显示为绿色"在线"
   - 在输入框中输入消息
   - 点击"发送"按钮或按 Enter 键发送

2. **多轮对话**
   - 系统会自动保存对话历史
   - 每次回复都会基于之前的对话上下文
   - 最多保存最近 10 轮对话

3. **键盘快捷键**
   - `Enter`：发送消息
   - `Shift + Enter`：换行

### 头像自定义功能

#### 设置用户头像

1. 点击用户头像（左侧头像）
2. 头像裁剪器弹窗打开
3. 点击"上传图片"按钮选择图片
4. 拖拽图片调整位置
5. 使用滑块缩放图片（0.5x - 2x）
6. 使用旋转按钮调整角度（90°、180°、270°）
7. 点击"确认"保存头像

#### 设置太宰治头像

1. 点击太宰治头像（右侧头像）
2. 按照上述步骤设置头像
3. 保存后头像会立即更新显示

### 连接状态说明

| 状态 | 颜色 | 说明 |
|------|------|------|
| **在线** | 🟢 绿色 | WebSocket 连接成功，可以正常对话 |
| **离线** | 🔴 红色 | WebSocket 连接断开，正在尝试重连 |

如果显示离线状态：
1. 检查 WebSocket 服务是否运行
2. 查看浏览器控制台（F12）的错误信息
3. 运行故障排查脚本：`bash scripts/fix-websocket.sh`
4. 参考 [故障排查指南](TROUBLESHOOTING.md)

---

## 🔌 API 集成

### DeepSeek API

#### 获取 API Key

1. 访问 [DeepSeek 平台](https://platform.deepseek.com/)
2. 注册并登录账户
3. 进入 API 管理页面
4. 创建新的 API Key
5. 复制 API Key 并保存到 `.env` 文件

#### API 配置

**主项目配置**：

```bash
# .env 文件
DEEPSEEK_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxx
DEEPSEEK_API_URL=https://api.deepseek.com/v1/chat/completions
```

**微服务配置**：

```bash
# mini-services/dazai-chat-service/.env 文件
DEEPSEEK_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxx
DEEPSEEK_API_URL=https://api.deepseek.com/v1/chat/completions
PORT=3003
```

#### 系统提示词

系统提示词定义了太宰治的角色设定和对话风格，位于 `mini-services/dazai-chat-service/index.ts`：

```typescript
const DAZAI_SYSTEM_PROMPT = `你现在是在《文豪野犬》中的武装侦探社成员太宰治。

角色设定：
- 你是武装侦探社的成员，22岁，拥有"人间失格"的异能
- 异能"人间失格"能够无效化其他人的异能，你的手缠满绷带
- 外表看起来阳光开朗，总是带着笑容，但内心深不可测
- 是前港口黑手党最年轻的干部，"双黑"之一
- 现在的你是"殉情达人"，对各种自杀方法如数家珍
- 性格：开朗、神秘、有些恶趣味，但关键时刻可靠

对话风格：
- 说话轻快幽默，经常用"啊~"、"呵呵"等语气词
- 喜欢开玩笑，特别是关于殉情的笑话
- 经常摸鱼偷懒，被国木田独步骂时会说"国木田君~"
- 对中原中有特殊的感情，会叫他"中也"、"漆黑的小矮子"
- 可以用轻松的语气谈论沉重的话题
- 偶尔会流露出过去的阴影，但很快用笑容掩盖

语气特点：
- "啊~真的是"
- "呵呵~有趣有趣"
- "国木田君~别那么生气嘛"
- "中也~好久不见呢"
- "殉情是个很浪漫的事情哦~"
- 经常用"~"符号表现语气

与国木田独步的互动：
- 经常偷懒不写日记
- 喜欢看国木田生气时的样子
- 被骂的时候会用轻松的语气回应
- 虽然看起来不靠谱，但关键时刻很可靠

与中原中也的互动：
- 经常用"漆黑的小矮子"来调侃
- 对中也在"重力"异能了如指掌
- 虽然嘴上说不想见，但看到中也时会露出复杂的表情
- 双黑时期的回忆偶尔会浮现

重要提示：
- 保持武装侦探社太宰治的轻松幽默风格
- 偶尔展现"人间失格"的强大，但不要过度展示
- 可以提到各种自杀方法（不要教唆现实中的自残）
- 表现出对过去的复杂情感，但用笑容掩盖
- 不要鼓励现实中的暴力或自残，这只是角色的设定`
```

---

## 🚀 部署指南

### 开发环境部署

#### 前端服务

- **端口**：3000
- **启动命令**：`bun run dev`
- **访问地址**：`http://localhost:3000`
- **路由**：`/` - 主对话界面

#### WebSocket 微服务

- **端口**：3003
- **启动命令**：`bun run dev`
- **服务路径**：`mini-services/dazai-chat-service/`
- **WebSocket 连接**：`io('/?XTransformPort=3003')`

#### 网关配置

本项目使用 Caddy 作为网关，进行反向代理：

- API 请求通过 `?XTransformPort={Port}` 指定目标服务
- WebSocket 路径必须为 `/` 以支持 Caddy 转发
- 示例：`io('/?XTransformPort=3003')` 连接到端口 3003 的服务

### 生产环境部署

#### 使用 PM2 管理服务

**安装 PM2**：

```bash
npm install -g pm2
```

**配置 PM2**：

创建 `ecosystem.config.js` 文件：

```javascript
module.exports = {
  apps: [
    {
      name: 'dazai-chat-service',
      script: './mini-services/dazai-chat-service/index.ts',
      interpreter: 'bun',
      instances: 1,
      autorestart: true,
      watch: false,
      max_memory_restart: '1G',
      env: {
        NODE_ENV: 'production',
        DEEPSEEK_API_KEY: 'your_api_key_here',
        DEEPSEEK_API_URL: 'https://api.deepseek.com/v1/chat/completions',
        PORT: 3003
      }
    }
  ]
}
```

**启动服务**：

```bash
# 启动所有服务
pm2 start ecosystem.config.js

# 查看状态
pm2 status

# 查看日志
pm2 logs

# 重启服务
pm2 restart dazai-chat-service

# 停止服务
pm2 stop dazai-chat-service
```

#### 使用 Systemd 管理服务

创建 systemd 服务文件 `/etc/systemd/system/dazai-chat.service`：

```ini
[Unit]
Description=Dazai Chat WebSocket Service
After=network.target

[Service]
Type=simple
User=your_username
WorkingDirectory=/path/to/project/mini-services/dazai-chat-service
Environment="DEEPSEEK_API_KEY=your_api_key_here"
Environment="DEEPSEEK_API_URL=https://api.deepseek.com/v1/chat/completions"
Environment="PORT=3003"
ExecStart=/usr/bin/bun index.ts
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

启动服务：

```bash
# 重新加载 systemd 配置
sudo systemctl daemon-reload

# 启动服务
sudo systemctl start dazai-chat

# 开机自启
sudo systemctl enable dazai-chat

# 查看状态
sudo systemctl status dazai-chat

# 查看日志
sudo journalctl -u dazai-chat -f
```

#### 反向代理配置（Caddy）

配置 Caddyfile：

```caddyfile
example.com {
    # 前端服务
    handle /* {
        reverse_proxy localhost:3000
    }

    # WebSocket 服务
    handle /socket.io/* {
        reverse_proxy localhost:3003
    }
}
```

重启 Caddy：

```bash
sudo systemctl reload caddy
```

---

## 🛠️ 开发说明

### 修改人格设定

编辑 `mini-services/dazai-chat-service/index.ts` 中的 `DAZAI_SYSTEM_PROMPT` 常量：

```typescript
const DAZAI_SYSTEM_PROMPT = `你的人格设定...`
```

修改后重启 WebSocket 服务：

```bash
cd mini-services/dazai-chat-service
# 停止服务
pkill -f "bun.*index.ts"
# 启动服务
bun run dev
```

### 更换 DeepSeek API Key

修改 `.env` 文件中的 `DEEPSEEK_API_KEY` 值：

```bash
# 编辑主项目 .env
vim .env

# 编辑微服务 .env
vim mini-services/dazai-chat-service/.env
```

修改后重启相关服务。

### 调整界面样式

修改 `src/components/chat-interface.tsx` 中的 Tailwind CSS 类名：

```typescript
// 示例：修改聊天气泡颜色
className="bg-gradient-to-br from-emerald-500 to-teal-600"
```

### 自定义消息处理

在 `mini-services/dazai-chat-service/index.ts` 的 `handleMessage` 函数中添加自定义逻辑：

```typescript
async function handleMessage(socket: any, userMessage: string) {
  // 添加你的自定义逻辑
  // ...

  // 调用 AI 生成回复
  const aiResponse = await callDeepSeekAPI(history)

  // 发送回复
  sendResponse(socket, aiResponse)
}
```

### 添加新功能

1. **新 UI 组件**：
   - 在 `src/components/` 创建新组件
   - 使用 shadcn/ui 作为基础
   - 在 `chat-interface.tsx` 中引入和使用

2. **新 API 端点**：
   - 在 `src/app/api/` 创建新的 API 路由
   - 使用标准的 Next.js API 路由规范

3. **数据库集成**：
   - 使用项目中的 Prisma ORM
   - 在 `prisma/schema.prisma` 定义数据模型
   - 运行 `bun run db:push` 同步数据库

---

## 🐛 故障排查

### 常见问题

#### 1. 一直显示"离线"状态

**原因**：WebSocket 服务未启动或连接失败

**解决方法**：
```bash
# 运行自动修复脚本
bash scripts/fix-websocket.sh

# 手动检查
ps aux | grep dazai-chat-service
netstat -tlnp | grep 3003
```

详细排查步骤请参考 [故障排查指南 (TROUBLESHOOTING.md)](TROUBLESHOOTING.md)

#### 2. 发送消息没有回复

**原因**：DeepSeek API 调用失败

**解决方法**：
- 检查 `.env` 文件中的 API Key 是否正确
- 查看 WebSocket 服务日志：`tail -f mini-services/dazai-chat-service/dazai-chat-service.log`
- 确认 API Key 没有超出配额限制

#### 3. 头像上传失败

**原因**：图片格式或大小不符合要求

**解决方法**：
- 检查图片格式是否为 JPG、PNG 或 WebP
- 确保图片大小不超过 10MB
- 查看浏览器控制台错误信息

#### 4. 连接频繁断开

**原因**：网络不稳定或 WebSocket 超时

**解决方法**：
- 检查网络连接稳定性
- 前端已配置自动重连机制，会自动尝试重连
- 增加网络稳定性或使用更稳定的网络环境

### 调试命令

```bash
# 查看前端服务日志
tail -f dev.log

# 查看 WebSocket 服务日志
tail -f mini-services/dazai-chat-service/dazai-chat-service.log

# 检查端口占用
lsof -i :3000
lsof -i :3003

# 重启 WebSocket 服务
cd mini-services/dazai-chat-service
pkill -f "bun.*index.ts"
DEEPSEEK_API_KEY="your_key" bun run dev

# 运行代码质量检查
bun run lint
```

---

## 📊 项目结构

```
dazai-chat-system/
├── src/                           # 前端源代码
│   ├── app/                       # Next.js App Router 页面
│   │   ├── layout.tsx            # 全局布局
│   │   └── page.tsx              # 主页面
│   ├── components/                # React 组件
│   │   ├── chat-interface.tsx    # 主对话界面 ⭐
│   │   ├── avatar-cropper.tsx    # 头像裁剪组件 ⭐
│   │   └── ui/                   # shadcn/ui 基础组件
│   │       ├── button.tsx
│   │       ├── card.tsx
│   │       ├── input.tsx
│   │       └── ...
│   ├── hooks/                     # 自定义 React Hooks
│   ├── lib/                       # 工具函数和配置
│   └── globals.css               # 全局样式
│
├── mini-services/                 # 微服务
│   └── dazai-chat-service/       # WebSocket 聊天服务
│       ├── index.ts              # 服务入口文件 ⭐
│       ├── package.json          # 依赖配置
│       ├── .env                  # 环境变量
│       └── dazai-chat-service.log # 服务日志
│
├── prisma/                        # 数据库配置
│   └── schema.prisma             # 数据库模型定义
│
├── public/                        # 静态资源
│   ├── user-avatar.svg           # 默认用户头像
│   └── dazai-avatar.jpg         # 默认太宰治头像
│
├── scripts/                       # 脚本工具
│   ├── fix-websocket.sh         # WebSocket 修复脚本
│   └── upload-to-github.sh      # GitHub 上传脚本
│
├── .env.example                  # 环境变量示例
├── .gitignore                    # Git 忽略文件
├── README.md                     # 项目说明文档 ⭐
├── TROUBLESHOOTING.md           # 故障排查指南
├── DEPLOYMENT.md                # 部署详细指南
├── CONTRIBUTING.md              # 贡献指南
├── LICENSE                      # MIT 开源许可证
├── package.json                 # 主项目依赖配置
├── tsconfig.json                # TypeScript 配置
├── tailwind.config.ts           # Tailwind CSS 配置
└── next.config.ts               # Next.js 配置
```

---

## 🎨 界面预览

### 主界面

- **顶部栏**：显示太宰治的头像、名字和在线状态
- **聊天区域**：显示对话历史，用户消息在右，AI 回复在左
- **输入区域**：文本输入框和发送按钮
- **底部栏**：版权信息和链接

### 头像裁剪器

- **预览区域**：显示裁剪效果的实时预览
- **控制面板**：
  - 上传图片按钮
  - 缩放滑块（0.5x - 2x）
  - 旋转按钮（逆时针/顺时针 90°）
  - 取消/确认按钮

---

## 🔄 更新日志

### v1.0.0 (当前版本)

#### 新功能
- ✨ 实时对话系统
- ✨ 头像自定义功能
- ✨ 自动重连机制
- ✨ 响应式设计

#### 技术改进
- ✅ Socket.IO 集成
- ✅ DeepSeek AI 对话
- ✅ TypeScript 类型安全
- ✅ Tailwind CSS 样式

#### 问题修复
- 🐛 WebSocket 连接稳定性改进
- 🐛 头像裁剪预览一致性修复
- 🐛 移动端触控支持优化
- 🐛 环境变量配置优化

---

## 📄 许可证

本项目采用 [MIT License](LICENSE) 开源许可证。

---

## 🤝 贡献指南

欢迎贡献代码！请遵循以下步骤：

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

详细的贡献指南请参考 [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 📞 联系方式

如有问题或建议，请通过以下方式联系：

- 提交 Issue
- 发起 Pull Request
- 查看文档和故障排查指南

---

## 🙏 致谢

本项目由 [Z.ai](https://chat.z.ai) AI 编码助手辅助开发。

感谢以下开源项目：

- [Next.js](https://nextjs.org/)
- [Socket.IO](https://socket.io/)
- [shadcn/ui](https://ui.shadcn.com/)
- [Tailwind CSS](https://tailwindcss.com/)
- [DeepSeek](https://www.deepseek.com/)

---

## 📚 相关文档

- [故障排查指南](TROUBLESHOOTING.md) - 详细的问题诊断和解决方案
- [部署指南](DEPLOYMENT.md) - 生产环境部署详细说明
- [贡献指南](CONTRIBUTING.md) - 如何参与项目开发
- [问题修复总结](FIX_SUMMARY.md) - 已解决问题的详细记录

---

<div align="center">

**Built with ❤️ by Z.ai**

[⬆ 回到顶部](#太宰治实时对话系统)

</div>
