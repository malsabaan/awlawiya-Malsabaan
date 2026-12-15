# Awlawiya_malsabaan | Software Engineering Practices for AI Systems
**Name:** Mohammad Alsabaan
**email:** malsabaan@gmail.com

**Project Scope:** 
Build one small production-style model service. 

##  Tech Stack & Key Components
- **Web Framework**: FastAPI
- **Validation Layer**: Pydantic v2
- **Runtime Security**: Standard Docker container running as non-root (User 10001)
- **Code Quality**: Ruff (Linting & Formatting) & MyPy (Strict Type Checking)
- **Tests**: Pytest



**System Architecture** 

```
              [ Client / Browser ]
                       │
                       │ Request (e.g. POST to /v1/predict)
                       ▼
             [ Host Port: 8081 ]  <--- External Port
                       │
        ─────── Docker Port Mapping ───────
                       │
             [ Container Port: 8000 ]
                       │
                       ▼
         ┌───────────────────────────┐
         │      FastAPI App          │
         │  (app/main.py: App Route) │
         └─────────────┬─────────────┘
                       │
                       │  Validates via Pydantic (TicketRequest)
                       ▼
         ┌───────────────────────────┐
         │       Domain Logic        │
         │   (app/domain.py: predict)│
         └─────────────┬─────────────┘
                       │
                       │  Uses loaded Model Weights
                       ▼
         ┌───────────────────────────┐
         │       Model Adapter       │
         │ (app/model_adapter.py)    │ <─── [ Model JSON (model/priority.json) ]
         └───────────────────────────┘
```


 **Components Breakdown:** 
 
1. Client / External Interface (Host Network)
Role: Represents any client or testing framework (such as scripts/smoke.py or pytest) communicating with our API.
Port Mapping: Accesses the API locally on Port 8081 (defined via .env.example). This request is mapped to Port 8000 inside the container.

2. FastAPI Application (app/main.py)
**Endpoints:**
/health (GET): Performs immediate system sanity checking (Returns 200 to indicate the webserver is running).
/ready (GET): Checks if the internal state has loaded the JSON model parameters. If the model fails to load, it returns a 503 Service Unavailable status.
/v1/predict (POST): Accepts structural JSON data, validates it using Pydantic, calls the internal prediction logic, and replies with standard outputs (priority, score, and model_version).

3. Validation Layer (Pydantic models inside app/main.py)
Ensures raw incoming JSON payloads are clean and strictly validated before reaching our analytical model logic:
hours_open: Limits to 0 up to 720 hours.
followups: Valid integers between 0 and 30.
service_interrupted: True/False.
Automatically denies any extra parameters to protect the pipeline.

4. Core Domain Logic (app/domain.py)
Exposes the predict(...) domain function. It matches inputs with our mathematical system to label outputs as either "normal" or "high" priority (Threshold limit set at 0.5).

5. Model Loading Adapter (app/model_adapter.py)
Reads static model configuration matrices from physical memory (model/priority.json).
Ensures all weight schemas match, boundaries are mathematically correct, and handles degraded graceful shutdowns if parameters are corrupted or missing.

6. Docker Engine (Dockerfile & compose.yaml)
Packages Python 3.12-slim, dependencies, structural scripts, and the dynamic JSON metadata.
Employs non-privileged systems (USER 10001) to protect server resources in runtime environments.

-----

#  Priority Classifier Service 

AI Software Engineering service to predict incoming ticket priority (normal vs. high) using a lightweight Linear Regression model. Built with Python 3.12, FastAPI, Pydantic, and containerized using Docker & Docker Compose.

---
**API Endpoints**
**Method**	  **Endpoint**	      **Description**
GET	          /health	             -- Immediate web server health check.
GET	          /ready	             -- Ready check (Returns 503 if model weights fail to load).
POST 	        /v1/predict          --	Predicts priority (normal/high) based on inputs.

---
**Project Directory Tree:**

awlawiya-malsabaan- project/
├── app/                      # Main
│   ├── __init__.py
│   ├── domain.py            
│   ├── main.py               
│   ├── model_adapter.py      
│   └── settings.py           
├── model/
│   └── priority.json         
├── tests/                    
│   ├── test_api.py
│   ├── test_behavior.py
│   └── test_core.py
├── Dockerfile                
├── compose.yaml              
└── pyproject.toml           

---
**Request Life-Cycle Sequence:**

[Client]               [FastAPI]             [Pydantic]           [Domain/Model]
   │                       │                     │                      │
   │─── POST /predict ────>│                     │                      │
   │                       │─── Validate Data ──>│                      │
   │                       │◄── [Success/200] ───│                      │
   │                       │                                            │
   │                       │──────────────── Calculate Score ──────────>│
   │                       │◄─────────────── Return Priority ───────────│
   │                       │
   │◄── Response (200) ────│


---
**Running Validation & Tests**
To execute tests and verify the code format:

# Run Ruff Lint/Format verification
ruff check app tests scripts
ruff format --check app tests scripts

# Run Pytest suite
pytest

----

This project was completed for the Software Engineering Practices for AI Systems workshop (project Awlawiya), delivered by SDAIA Academy as a three-day program. Session: December 2026. Training-program reference: 

@ **https://github.com/SDAIAAcademy** 
