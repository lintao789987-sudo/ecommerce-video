# 🎬 电商视频平台

全栈电商视频平台项目，基于 Vue 3 + FastAPI 构建。

## 🛠️ 技术栈

| 层级 | 技术 |
|------|------|
| 前端 | Vue 3 + Vite + TypeScript |
| 后端 | Python FastAPI |
| 数据库 | PostgreSQL / SQLite |

## 📁 项目结构

```
ecommerce-video/
├── frontend/          # Vue 3 前端项目
│   ├── src/
│   │   ├── App.vue
│   │   ├── main.ts
│   │   ├── style.css
│   │   └── components/
│   ├── vite.config.ts
│   ├── tsconfig.json
│   └── package.json
├── backend/           # FastAPI 后端项目
│   ├── app/
│   │   ├── __init__.py
│   │   └── main.py
│   └── requirements.txt
└── README.md
```

## 🚀 快速开始

### 前端

```bash
cd frontend
npm install
npm run dev
```

前端运行在 http://localhost:5173

### 后端

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

后端运行在 http://localhost:8000

## 📬 联系方式

- 微信号：**cwzyzm88**

## 📄 许可证

MIT License
