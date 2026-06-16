<div align="center">

# 🏦 World's Largest Banks — ETL Pipeline

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)
[![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4-green?style=for-the-badge&logo=python&logoColor=white)](https://pypi.org/project/beautifulsoup4/)

A complete **Extract → Transform → Load (ETL)** pipeline that scrapes real-world data on the world's largest banks from Wikipedia, converts market capitalizations into multiple currencies using live exchange rates, stores results in both CSV and SQLite, and logs every step of the process.

</div>

---

## ✨ What It Does

| Step | Description |
|---|---|
| **Extract** | Scrapes the top banks and their market cap (USD Billions) from Wikipedia via `requests` + `BeautifulSoup` |
| **Transform** | Converts market cap into **GBP**, **EUR**, and **INR** using exchange rates from a local CSV |
| **Load → CSV** | Saves the transformed data to `Largest_banks_data.csv` |
| **Load → DB** | Stores data in a **SQLite** database (`Banks.db`) for querying |
| **Query** | Runs 3 SQL queries: full table, average GBP market cap, top 5 banks by name |
| **Log** | Every stage is timestamped and written to `code_log.txt` |

---

## 🏗️ ETL Pipeline Flow

```
┌─────────────────────────────────────────────┐
│             DATA SOURCE                      │
│  Wikipedia — List of Largest Banks (2023)   │
│  (Archived via web.archive.org)             │
└────────────────────┬────────────────────────┘
                     │ requests + BeautifulSoup
                     ▼
┌─────────────────────────────────────────────┐
│                 EXTRACT                      │
│  • Bank Name                                │
│  • Market Cap (USD Billion)                 │
└────────────────────┬────────────────────────┘
                     │ exchange_rate.csv
                     ▼
┌─────────────────────────────────────────────┐
│                TRANSFORM                     │
│  • MC_USD_Billion  (original)               │
│  • MC_GBP_Billion  (× GBP rate)            │
│  • MC_EUR_Billion  (× EUR rate)            │
│  • MC_INR_Billion  (× INR rate)            │
└──────────┬──────────────────────┬───────────┘
           │                      │
           ▼                      ▼
┌──────────────────┐   ┌──────────────────────┐
│   LOAD → CSV     │   │    LOAD → SQLite DB   │
│ Largest_banks_   │   │  Banks.db             │
│ data.csv         │   │  Table: Largest_banks │
└──────────────────┘   └──────────┬────────────┘
                                  │ SQL Queries
                                  ▼
                       ┌──────────────────────┐
                       │   QUERY RESULTS       │
                       │  • Full table         │
                       │  • AVG GBP Market Cap │
                       │  • Top 5 Banks        │
                       └──────────────────────┘
                                  │
                                  ▼
                       ┌──────────────────────┐
                       │      code_log.txt     │
                       │  Timestamped logging  │
                       │  of every ETL stage   │
                       └──────────────────────┘
```

---

## 📁 Project Structure

```
World-s-Largest-Banks-ETL/
│
├── banks_project.py          # Main ETL script
├── exchange_rate.csv         # Currency exchange rates (USD → GBP, EUR, INR)
├── Largest_banks_data.csv    # Output: transformed data (generated on run)
├── Banks.db                  # Output: SQLite database (generated on run)
└── code_log.txt              # Output: execution log (generated on run)
```

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| `requests` | HTTP requests to fetch Wikipedia page |
| `BeautifulSoup4` | HTML parsing and web scraping |
| `pandas` | Data manipulation and transformation |
| `numpy` | Rounding during currency conversion |
| `sqlite3` | Local database storage and SQL querying |
| `datetime` | Timestamping log entries |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/asadafridi567/World-s-Largest-Banks-ETL.git
cd World-s-Largest-Banks-ETL
```

### 2. Install dependencies
```bash
pip install requests beautifulsoup4 pandas numpy
```

### 3. Run the ETL pipeline
```bash
python banks_project.py
```

### 4. Output
After running, these files will be created/updated:

| File | Contents |
|---|---|
| `Largest_banks_data.csv` | Transformed bank data with all 4 currency columns |
| `Banks.db` | SQLite database with the `Largest_banks` table |
| `code_log.txt` | Timestamped log of every ETL stage |

---

## 🗃️ Sample Output

### Transformed Data (CSV/DB)
| Name | MC_USD_Billion | MC_GBP_Billion | MC_EUR_Billion | MC_INR_Billion |
|---|---|---|---|---|
| JPMorgan Chase | 432.92 | 346.34 | 402.62 | 35910.71 |
| Bank of America | 231.52 | 185.22 | 215.31 | 19204.58 |
| ICBC | 194.56 | 155.65 | 181.00 | 16138.75 |
| ... | ... | ... | ... | ... |

### SQL Queries Run
```sql
-- 1. Full table
SELECT * FROM Largest_banks;

-- 2. Average market cap in GBP
SELECT AVG(MC_GBP_Billion) FROM Largest_banks;

-- 3. Top 5 banks by name
SELECT Name FROM Largest_banks LIMIT 5;
```

### Sample Log (`code_log.txt`)
```
2023-Sep-08-12:00:01 : Preliminaries complete. Initiating ETL process
2023-Sep-08-12:00:03 : Data extraction complete. Initiating Transformation process
2023-Sep-08-12:00:03 : Data transformation complete. Initiating Loading process
2023-Sep-08-12:00:03 : Data saved to CSV file
2023-Sep-08-12:00:03 : SQL Connection initiated
2023-Sep-08-12:00:03 : Data loaded to Database as a table, Executing queries
2023-Sep-08-12:00:03 : Process Complete
2023-Sep-08-12:00:03 : Server Connection closed
```

---

## 👨‍💻 Author

**Muhammad Asad** — Data Engineer & Python Developer

[![Email](https://img.shields.io/badge/Email-muasad007%40gmail.com-red?style=flat-square&logo=gmail&logoColor=white)](mailto:muasad007@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-asadafridi567-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/asadafridi567)
[![EpubForge](https://img.shields.io/badge/Live%20Project-EpubForge-38BDF8?style=flat-square&logo=vercel&logoColor=white)](https://www.epubforge.com)
