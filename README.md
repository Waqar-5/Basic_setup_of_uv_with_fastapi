# 🚀 Ultimate FastAPI Setup & Run with Uvicorn

Welcome to the **strongest, most comprehensive guide** for setting up FastAPI in Python — designed for **absolute beginners, intermediate developers, and advanced programmers**. By following this, anyone can **create, run, and test FastAPI projects confidently**.

---

## 🌟 Why This Guide is Different

* Step-by-step **from zero to working FastAPI**
* All commands explained clearly
* Best practices included for **development-ready projects**
* Covers **common mistakes, running, and testing**
* Works on **Windows, Mac, and Linux**
* Portfolio-ready instructions

---

## 📦 Prerequisites

Before you start, make sure you have:

* **Python 3.9+**
* **pip** (comes with Python)
* **VS Code** (or any code editor)

Check versions:

```bash
python --version      # Check Python version
pip --version         # Check pip version
```

---

## 1️⃣ Initialize Project

### 1. Create Project Folder

```bash
mkdir fastapi-project
cd fastapi-project
```

### 2. Initialize Project with `uv` CLI (optional)

```bash
uv init fastapi-project
uv add fastapi[standard]
```

**What this does:**

* Creates project structure
* Installs FastAPI and standard dependencies
* Prepares Python environment for your project

---

## 2️⃣ Create FastAPI Application

### File: `main.py`

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}
```

**Explanation:**

* `app = FastAPI()` → Creates FastAPI application
* `@app.get("/")` → Root route returns JSON `{"Hello": "World"}`

---

## 3️⃣ Set Up Virtual Environment

### Windows CMD:

```bash
.venv\Scripts\activate
```

### Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

**Check activation:** `(venv)` should appear in the terminal prompt.

---

## 4️⃣ Run FastAPI Application

### Option 1: Using Uvicorn directly

```bash
uvicorn main:app --reload
```

**Explanation:**

* `main` → Python file name (without `.py`)
* `app` → FastAPI instance inside `main.py`
* `--reload` → Automatically reloads server when code changes

### Option 2: Using FastAPI CLI (if installed)

```bash
fastapi dev main.py
```

**Equivalent to:** `uvicorn main:app --reload`

---

## 5️⃣ Access Your API

After running, open your browser:

* Root endpoint: [http://127.0.0.1:8000](http://127.0.0.1:8000)

Expected output:

```json
{
  "Hello": "World"
}
```

* Swagger docs: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

> You can test your API directly in Swagger UI or use **Thunder Client / Postman** in VS Code.

---

## 6️⃣ Deactivate Virtual Environment

When done:

```bash
deactivate
```

---

## 7️⃣ Folder Structure Example

```text
fastapi-project/
├── main.py          # FastAPI code
├── .venv/           # Virtual environment folder
├── requirements.txt # Optional: saved dependencies
└── README.md        # This guide
```

---

## 8️⃣ Save Dependencies (Optional)

Freeze installed packages for sharing:

```bash
pip freeze > requirements.txt
```

Install in a new environment later:

```bash
pip install -r requirements.txt
```

---

## 9️⃣ Common Beginner Mistakes

| Mistake                                  | Fix                                                      |
| ---------------------------------------- | -------------------------------------------------------- |
| Running `.py` directly without virtual env | Always activate VE first                                  |
| Using wrong command like `fastapi run dev`| Use `fastapi dev main.py` or `uvicorn main:app --reload` |
| Forgetting to install FastAPI             | `uv add fastapi[standard]` or `pip install fastapi[standard]` |

---

## 🔧 Commands Summary

```bash
mkdir fastapi-project                     # Create project folder
cd fastapi-project                        # Go inside folder
uv init fastapi-project                   # Initialize project (optional)
uv add fastapi[standard]                  # Install FastAPI & dependencies
.venv\Scripts\activate                   # Activate virtual environment (CMD)
.venv\Scripts\Activate.ps1               # Activate VE (PowerShell)
uvicorn main:app --reload                 # Run FastAPI in dev mode
fastapi dev main.py                        # Alternative FastAPI CLI run
deactivate                                # Deactivate virtual environment
pip freeze > requirements.txt             # Save dependencies
pip install -r requirements.txt           # Install dependencies from file
```

---

## 🧠 Advanced Tips

* Use **`--reload`** only in development mode  
* Test API with `/docs` (Swagger) or Thunder Client  
* Organize code in **subfolders** for larger projects  
* For production, consider **Uvicorn + Gunicorn** or **Docker deployment**  

---

## ⭐ Final Words

This README is **all-in-one for beginners and pros**, covering:

* Project setup
* Virtual environment
* Running FastAPI
* Testing with Swagger and Thunder Client
* Common errors & fixes
* Advanced best practices

Clone, follow, and run confidently.

Happy FastAPIng! 🚀
