# FastAPI — Day 1 Assignment

A simple e-commerce store API built with **FastAPI** as part of the internship training program.

## 🚀 How to Run

```bash
pip install fastapi uvicorn
uvicorn main:app --reload
```

Open **http://127.0.0.1:8000/docs** for Swagger UI.

## 📋 Endpoints

| # | Endpoint | Description |
|---|----------|-------------|
| Q1 | `GET /products` | List all 7 products |
| Q2 | `GET /products/category/{name}` | Filter by category |
| Q3 | `GET /products/instock` | Only in-stock products |
| Q4 | `GET /store/summary` | Store overview (totals, categories) |
| Q5 | `GET /products/search/{keyword}` | Case-insensitive name search |
| ⭐ | `GET /products/deals` | Cheapest & most expensive product |

## 📁 Folder Structure

```
JAKKOJU_VIKASRAJ_FASTAPI/
├── main.py
├── README.md
└── ASSIGNMENT 1/
    ├── main.py
    ├── Q1_Output.png
    ├── Q2_Output.png
    ├── Q3_Output.png
    ├── Q4_Output.png
    ├── Q5_Output.png
    └── Bonus_Output.png
```

## 🛠 Tech Stack

- **Python 3**
- **FastAPI**
- **Uvicorn**
