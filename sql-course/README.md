# SQL with Python — From Data Structures to Databases

Practice notebooks for a 4-slide introduction to SQL for Data Structures students.
Each notebook installs a **real MySQL server inside Google Colab**. You need no account and no deployment. Just click a badge and run the cells top to bottom.

| Slide | Topic | Practice |
|---|---|---|
| 1 | From Data Structures to Tables | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mudassar66/Buss-Dev/blob/main/sql-course/01_Data_Structures_to_Tables.ipynb) |
| 2 | Python List vs SQL | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mudassar66/Buss-Dev/blob/main/sql-course/02_Python_List_vs_SQL.ipynb) |
| 3 | How Python Talks to MySQL (connection, cursor, commit) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mudassar66/Buss-Dev/blob/main/sql-course/03_Python_MySQL_Connection_Cursor.ipynb) |
| 4 | CRUD, Index and JOIN | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mudassar66/Buss-Dev/blob/main/sql-course/04_CRUD_Index_Join.ipynb) |

## What students learn
- **Slide 1:** struct → row, array → table, hash-map key → PRIMARY KEY, tree → INDEX, pointer → FOREIGN KEY
- **Slide 2:** imperative loops (*how*) vs declarative SQL (*what*), and persistence
- **Slide 3:** `connect` → `cursor` → `execute` → `fetch` → `commit` / `rollback` → `close`, plus `%s` parameters against SQL injection
- **Slide 4:** CRUD, rows as list/dict, `EXPLAIN` before and after an index on 100k rows, FOREIGN KEY and JOIN

## Notes
- MySQL runs inside the Colab runtime. If the runtime resets, run the **Step 0** cell again. The data is not kept.
- Notebook 3 has an optional cell that runs the same code against a free cloud MySQL-compatible database (TiDB Cloud Starter).
- Solutions are hidden under **Show solution** below each exercise.
