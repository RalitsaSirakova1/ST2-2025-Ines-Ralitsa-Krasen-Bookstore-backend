# ST2-2025-Team-Booktopia

### Authors  
**Ралица, Инес, Красен**

---

## Overview

**Booktopia** is a full-stack web application that combines a **FastAPI backend**, a **React + TypeScript frontend**, and an optional **local LLM assistant (LLaMA / Ollama)** for intelligent book search and recommendations.

The platform provides a realistic online bookstore experience with:
- Secure user registration & login (JWT authentication)  
- Role-based admin panel for managing users, products, and categories  
- Public product browsing with type and category filters  
- Shopping cart functionality  
- AI-powered chat assistant for natural-language queries  

---

## Structure

| Directory | Purpose |
|------------|----------|
| **/app/** | FastAPI backend – routes, models, database, and authentication |
| **/frontend/** | React + TypeScript frontend |
| **/public/uploads/** | Product images and static files |
| **/models/** | Local LLaMA model (GGUF format) |
| **/venv/** | Python virtual environment (excluded from Git) |

---

## Requirements

- **Python 3.10 – 3.12**
- **Node.js 20+ / npm**
- **PostgreSQL** (or SQLite for local testing)
- **Ollama** or **llama.cpp** (optional for AI assistant)
- **Visual Studio Code** or **PyCharm** recommended

---

## Start Instructions

### 1. Backend (FastAPI)

#### Setup
```bash
cd app
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

#### Initialize Database
```bash
alembic upgrade head
```

#### Run Backend
```bash
uvicorn app.main:app --reload
```

Backend available at → **http://127.0.0.1:8000**

---

### 2. Frontend (React)

#### Setup
```bash
cd frontend
npm install
```

#### Run Frontend
```bash
npm run dev
```

Frontend available at → **http://localhost:5173**

---

### 3. Optional: Local AI Chat Assistant

#### Install Ollama
Download and install from [https://ollama.ai](https://ollama.ai)

#### Pull the model
```bash
ollama pull llama3
```

#### Start Ollama server
```bash
ollama serve
```

In your `.env` for FastAPI:
```
MODEL_ENDPOINT=http://localhost:11434
MODEL_NAME=llama3
```

---

## Testing

- Register a new user and log in  
- Add categories and products as **admin**  
- Filter products by category or type (Books / Accessories)  
- Add items to the shopping cart  
- Try the chat assistant:  
  > Example prompt: *“Show me science fiction books under $30 with high rating”*

---

## Used Design Patterns

| Pattern | Location | Purpose |
|----------|-----------|----------|
| **MVC** | React + FastAPI separation | Clear separation of logic and UI |
| **Repository** | `app/repositories/` | Database logic abstraction |
| **DTO (Schema)** | `app/schemas/` | Validated data exchange |
| **Dependency Injection** | `Depends(get_db)` | Clean database session handling |
| **Decorator** | `@admin_required` | Access restriction for admin routes |
| **Observer (Context)** | React AuthContext | Real-time navbar updates on login/logout |
| **Adapter / Gateway** | `llm_service.py` | Converts AI API responses to standard format |

---

## Release Checklist

### Environment
- Python 3.10+ installed  
- Node.js 20+ installed  
- PostgreSQL configured  
- Dependencies installed (`pip install -r requirements.txt`, `npm install`)  

### Backend
- `.env` properly set  
- Database migrated (`alembic upgrade head`)  
- `uvicorn app.main:app --reload` runs successfully  

### Frontend
- `.env` includes:  
  ```
  VITE_API_BASE=http://127.0.0.1:8000
  ```
- `npm run dev` starts app normally  
- Admin panel visible for role `admin`  
- CRUD operations work correctly  

### LLM Assistant (Optional)
- `ollama serve` running  
- Model available (e.g. llama3)  
- `/chat` endpoint reachable  

### Security
- JWT tokens validated in protected routes  
- Admin-only endpoints blocked for regular users  
- Tokens expire automatically  
- No raw SQL — only parameterized queries  

---

## Troubleshooting

| Problem | Cause | Fix |
|----------|--------|-----|
| **403 Forbidden** | Missing or invalid JWT | Log in again as admin |
| **AI not responding** | Ollama not running | Run `ollama serve` |
| **Frontend blank** | Wrong `VITE_API_BASE` URL | Update `.env` |
| **DB error** | Migration missing | Run `alembic upgrade head` |
| **Slow AI answers** | Model too heavy | Use smaller quant (Q4_K_M) |

---

## Demo Script (Defence)

1️Start backend:  
```bash
uvicorn app.main:app --reload
```

2️Start frontend:  
```bash
npm run dev
```

3️Login as **admin**  
4️Add new categories and products  
5️Filter by category and view product details  
6️Add product to cart  
7️Open AI assistant and request recommendations  
8️Show admin-only protection in effect  

---

## Summary

Booktopia is a complete bookstore system featuring:
- FastAPI backend with JWT & role-based access  
- React frontend with filters, cart, and admin panel  
- Optional AI chat assistant with local Llama model  

The project demonstrates modern **full-stack architecture**, secure authentication, and integration of **local AI** into a practical web app.
