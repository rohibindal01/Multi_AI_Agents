# 🚀 Project Title

A full-stack AI/ML application that integrates a **FastAPI backend** with a **Streamlit frontend**, orchestrated through a central Python script for seamless execution.

---

## 📌 1. Basic Flow of the Project

1. The project starts execution from `main.py`.
2. Environment variables are loaded using `.env`.
3. The backend service is initialized:
   - Runs a FastAPI app using **Uvicorn** on `127.0.0.1:9999`.
4. A slight delay (`time.sleep(2)`) ensures backend readiness.
5. The frontend service is launched:
   - Runs a **Streamlit UI**.
6. Both services operate concurrently:
   - Backend handles API requests.
   - Frontend interacts with users and communicates with backend APIs.
7. Logging and exception handling ensure robustness and traceability.

---

## 🛠️ 2. Technologies Used

### 🔹 Backend
- FastAPI – API development  
- Uvicorn – ASGI server  

### 🔹 Frontend
- Streamlit – Interactive UI  

### 🔹 Core Python Libraries
- subprocess – Run services  
- threading – Parallel execution  
- time – Execution control  
- python-dotenv – Environment variable management  

### 🔹 Custom Modules
- logger – Logging system  
- custom_exception – Structured exception handling  

---

### 📌 Flow Explanation

1. `main.py` acts as the central controller.
2. Backend starts in a separate thread using **Uvicorn (FastAPI)**.
3. Frontend starts in the main thread using **Streamlit**.
4. Streamlit UI sends requests to FastAPI APIs.
5. FastAPI processes logic and returns responses.
6. Logging and exception handling run throughout the pipeline.
---

## 📖 4. Information About the Project

This project is designed as a **modular full-stack application** combining:

- A **backend API service** for processing logic (e.g., ML models, data handling).
- A **frontend interface** for user interaction and visualization.
- A **central orchestrator (`main.py`)** that ensures both services run smoothly together.

### ✨ Key Features

- ✅ Parallel execution of backend and frontend  
- ✅ Structured logging for debugging  
- ✅ Custom exception handling for reliability  
- ✅ Scalable architecture for ML/AI integration  
- ✅ Clean separation of concerns (frontend vs backend)  

### ⚙️ How It Works

- The backend is started in a **separate thread**, allowing it to run independently.
- The frontend is launched afterward and interacts with backend APIs.
- Errors are captured using a **custom exception class** and logged properly.

---

## ▶️ How to Run the Project

```bash
# Install dependencies
pip install -r requirements.txt

# Run the project
python main.py
