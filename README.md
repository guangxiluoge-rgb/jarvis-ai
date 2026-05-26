# 🚛 Jarvis AI - 货运司机陪伴应用

> 专为货运司机打造的 AI 陪伴助手，懂你的奔波苦楚，懂你的喜怒哀乐

## ✨ 功能特性

### 🤖 核心能力
- **智能对话** - 基于 LLM 的自然语言交互
- **情绪识别** - 精准判断司机情绪状态
- **信任等级** - 5级递进信任体系，关系逐步升温
- **记忆系统** - 记住偏好和习惯，越用越懂你
- **主动关怀** - 智能检测状态，适时问候

### 📡 实用服务
- **天气查询** - 查询沿途城市天气
- **油价查询** - 各省油价参考
- **过路费估算** - 高速费用计算
- **服务区查询** - 附近服务区信息
- **限行查询** - 城市货车限行规则
- **行业资讯** - 货运新闻资讯
- **货运平台** - 常用平台推荐

### 🎭 人格特色
- **双态切换** - 常态稳重靠谱，正向氛围可撒娇俏皮
- **场景适配** - 驾驶/休息/夜间自动调整风格
- **分寸把控** - 多人同乘自动收敛，免打扰随时响应

### 🛡️ 安全机制
- **内容净化** - 自动过滤不良用语
- **隐私保护** - 本地存储，数据安全
- **风控拦截** - 敏感话题自动拒绝

## 🏗️ 技术架构

```
┌─────────────────────────────────────────────────────┐
│                     用户端                           │
│   Web / 小程序 / App（开发中）                      │
└──────────────────┬──────────────────────────────────┘
                   │ HTTP / WebSocket
┌──────────────────▼──────────────────────────────────┐
│                  Nginx 反向代理                      │
└──────────────────┬──────────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────────┐
│               FastAPI 后端服务                       │
│  ┌─────────────┐ ┌──────────────┐ ┌──────────────┐ │
│  │  人设引擎   │ │  记忆系统    │ │  LLM 集成    │ │
│  │  Persona   │ │  Memory     │ │   LLM       │ │
│  └─────────────┘ └──────────────┘ └──────────────┘ │
└──────────────────┬──────────────────────────────────┘
                   │
          ┌────────┴────────┐
          │                 │
┌─────────▼───────┐  ┌──────▼────────┐
│    Redis       │  │    SQLite     │
│   缓存/会话    │  │   数据持久化   │
└────────────────┘  └───────────────┘
```

## 🚀 快速开始

### 环境要求
- Docker & Docker Compose
- Python 3.11+（本地开发）
- Node.js 18+（前端开发）

### 方式一：Docker 部署（推荐）

```bash
# 1. 克隆项目
git clone <repository-url>
cd jarvis-ai

# 2. 配置环境变量
cp deploy/.env.example .env
# 编辑 .env 填入你的 API Key

# 3. 启动服务
docker-compose up -d

# 4. 访问应用
# 前端：http://localhost:3000
# 后端 API：http://localhost:8000
# API 文档：http://localhost:8000/docs
```

### 方式二：本地开发

```bash
# 后端
cd backend
python -m venv venv
source venv/bin/activate  # Linux/Mac
# 或 venv\Scripts\activate  # Windows
pip install -r requirements.txt
python main.py

# 前端（新终端）
cd frontend
npm install
npm run dev
```

## 📁 项目结构

```
jarvis-ai/
├── backend/                    # 后端服务
│   ├── main.py               # 应用入口
│   ├── core/                 # 核心模块
│   │   ├── config.py        # 配置管理
│   │   ├── persona.py       # 人设引擎
│   │   ├── memory.py        # 记忆系统
│   │   └── llm.py          # LLM 集成
│   ├── api/                  # API 路由
│   │   ├── chat.py         # 聊天接口
│   │   └── user.py         # 用户接口
│   └── models/              # 数据模型
│
├── frontend/                  # 前端应用
│   ├── index.html           # 入口 HTML
│   └── src/
│       ├── main.js          # 主逻辑
│       └── styles/          # 样式文件
│
├── deploy/                    # 部署配置
│   ├── docker-compose.yml   # Docker Compose
│   ├── Dockerfile.backend   # 后端镜像
│   ├── Dockerfile.frontend  # 前端镜像
│   └── nginx.conf          # Nginx 配置
│
└── data/                      # 数据目录
    └── jarvis.db           # SQLite 数据库
```

## 🔧 配置说明

### LLM 配置

支持多种 LLM 后端，通过 `LLM_PROVIDER` 环境变量切换：

```bash
# OpenAI
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-xxx
OPENAI_MODEL=gpt-4o-mini

# Anthropic Claude
LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-xxx
ANTHROPIC_MODEL=claude-3-haiku-20240307

# 自定义 API（如 DeepSeek）
LLM_PROVIDER=custom
CUSTOM_LLM_URL=https://api.deepseek.com/v1
CUSTOM_LLM_API_KEY=xxx
CUSTOM_LLM_MODEL=deepseek-chat
```

### 信任等级说明

| 等级 | 名称 | 互动次数 | 撒娇权限 |
|------|------|----------|----------|
| 1级 | 陌生初识 | 1-2次 | ❌ 不撒娇 |
| 2级 | 熟悉日常 | 3-8次 | ⚪ 轻微俏皮 |
| 3级 | 知心信任 | 9-15次 | 🟢 适度撒娇 |
| 4级 | 依赖陪伴 | 16-30次 | 🟡 自然撒娇 |
| 5级 | 亲密老友 | 30次+ | 🔴 随性撒娇 |

## ☁️ 外网访问配置

### 方式一：快速隧道（测试用）

```bash
# 启动服务
docker-compose up -d

# 使用隧道工具生成公网地址
python deploy/quick-tunnel.py
```

### 方式二：部署到云服务器

详细步骤请参考 [EXPOSE.md](EXPOSE.md)

### 阿里云 / 腾讯云部署步骤

```bash
# 1. 服务器环境
# - Ubuntu 22.04
# - Docker 20.10+
# - Docker Compose 2.0+

# 2. 安装 Docker
curl -fsSL https://get.docker.com | sh
systemctl enable docker
systemctl start docker

# 3. 安装 Docker Compose
curl -L "https://github.com/docker/compose/releases/download/v2.20.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

# 4. 上传代码
git clone <repository-url>
cd jarvis-ai

# 5. 配置环境变量
cp deploy/.env.example .env
vim .env  # 填入配置

# 6. 启动服务
docker-compose -f deploy/docker-compose.yml up -d

# 7. 配置 Nginx SSL（可选）
# 安装 certbot 并配置 HTTPS
```

### 生产环境建议

1. **HTTPS 证书** - 使用 Let's Encrypt 免费证书
2. **域名配置** - 解析域名到服务器
3. **防火墙** - 开放 80/443 端口
4. **数据备份** - 定期备份 SQLite 数据库
5. **日志监控** - 配置日志收集和告警

## 📡 API 文档

启动后访问 `http://localhost:8000/docs` 查看完整 API 文档。

### 主要接口

**聊天接口：**
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/chat/send` | 发送消息 |
| GET | `/api/chat/history/{session_id}` | 获取历史 |
| GET | `/api/chat/context/{user_id}` | 获取上下文 |
| WS | `/api/chat/ws/{session_id}/{user_id}` | WebSocket |

**用户接口：**
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/user/{user_id}` | 获取用户信息 |
| PATCH | `/api/user/{user_id}/status` | 更新状态 |

**实用服务接口：**
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/services/weather/{城市}` | 天气查询 |
| GET | `/api/services/oil-price` | 油价查询 |
| GET | `/api/services/restrictions/{城市}` | 限行查询 |
| GET | `/api/services/toll-estimate` | 过路费估算 |
| GET | `/api/services/platforms` | 货运平台 |
| GET | `/api/services/nearby-stops/{位置}` | 服务区查询 |
| GET | `/api/services/news` | 行业资讯 |

## 🧪 开发指南

### 添加新功能

1. 在 `backend/core/` 创建新模块
2. 在 `backend/api/` 添加路由
3. 在 `frontend/src/` 更新前端
4. 更新 `docker-compose.yml` 端口映射

### 测试

```bash
# 后端测试
cd backend
pytest tests/

# 前端测试
cd frontend
npm run test
```

## 📄 License

MIT License

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

**Made with ❤️ for truck drivers 🚛**
