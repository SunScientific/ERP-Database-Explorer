# ERP Database Explorer 🗄️

A Python + Jupyter Notebook environment for exploring and analyzing data in the **Sun Scientific Azure SQL Database** (ERP system).

---

## 📋 Features

- **Secure credential management** via `.env` file (never hardcoded)
- **Azure SQL Database connection** using SQLAlchemy + PyODBC + ODBC Driver 18
- **Database exploration**: list databases, tables, preview data
- **Interactive visualizations** with Plotly, Matplotlib, and Seaborn
- **Pandas-powered** data analysis

---

## 🔧 Prerequisites

- Python 3.9+
- [Microsoft ODBC Driver 18 for SQL Server](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server)
- Git

---

## 🚀 Setup

### 1. Clone the repo
```bash
git clone https://github.com/SunScientific/ERP-Database-Explorer.git
cd ERP-Database-Explorer
```

### 2. Create & activate virtual environment
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure credentials
Copy `.env.example` to `.env` and fill in your credentials:
```bash
cp .env.example .env
```

Edit `.env`:
```
DB_SERVER=sunscientificsql.database.windows.net
DB_PORT=1433
DB_USERNAME=your_username
DB_PASSWORD=your_password
DB_NAME=your_database
DB_DRIVER=ODBC Driver 18 for SQL Server
```

### 5. Launch Jupyter
```bash
jupyter notebook
```

Open `db_explorer.ipynb` and run all cells.

---

## 📁 Project Structure

```
ERP-Database-Explorer/
├── db_explorer.ipynb   # Main exploration notebook
├── requirements.txt    # Python dependencies
├── .env                # Credentials (not committed)
├── .env.example        # Credential template
├── .gitignore          # Excludes secrets & build artifacts
└── README.md           # This file
```

---

## ⚠️ Security

- **Never commit `.env`** — it is excluded via `.gitignore`
- All credentials are loaded at runtime via `python-dotenv`

---

## 📊 Database Connection

| Parameter | Value |
|-----------|-------|
| Server    | sunscientificsql.database.windows.net |
| Port      | 1433  |
| Driver    | ODBC Driver 18 for SQL Server |
| Auth      | SQL Authentication |

---

*Maintained by Sun Scientific*
