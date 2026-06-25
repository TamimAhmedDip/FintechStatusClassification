# CRM Ticket Classification API

## Overview

This API classifies customer support tickets into predefined categories and returns:

* Case Type
* Severity
* Department
* Agent Summary
* Human Review Requirement
* Confidence Score

## Live Deployment

Base URL:

```text
https://your-render-app.onrender.com
```

Health Check:

```text
GET /health
```

Ticket Classification:

```text
POST /sort-ticket
```

## Local Setup

### 1. Clone Repository

```bash
git clone <repository-url>
cd <repository-folder>
```

### 2. Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run Application

```bash
uvicorn app:app --reload
```

API will be available at:

```text
http://localhost:8000
```

Swagger Documentation:

```text
http://localhost:8000/docs
```

## Sample Request

```json
{
  "ticket_id": "T-001",
  "message": "I sent 3000 to wrong number"
}
```

## Run Tests

```bash
pytest
```

## Deployment

Hosted on Render.

Build Command:

```bash
pip install -r requirements.txt
```

Start Command:

```bash
uvicorn app:app --host 0.0.0.0 --port $PORT
```
