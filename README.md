# SQL untuk Data Engineer Basic

Repository ini ditujukan untuk pembelajaran **SQL untuk Data** (querying, join, agregasi) menggunakan MySQL / PostgreSQL / SQLite. 

## 📚 Ringkasan

* **Topik utama:** SELECT, WHERE, JOIN, GROUP BY, HAVING, agregasi, window functions, CTE, subquery, optimasi query.
* **DBMS yang dipakai:** SQLite (mudah untuk mulai), MySQL, PostgreSQL (opsional untuk deployment/compatibility).
* **Output akhir:** Analisis dataset publik (mis. dataset penjualan, dataset transportasi, dataset kesehatan), notebook ringkasan, dan file SQL yang bisa dijalankan.

---

## 🎯 Learning goals (hasil belajar)

1. Menulis query SQL untuk eksplorasi data (filtering, sorting, pemilihan kolom).
2. Menggabungkan beberapa tabel menggunakan INNER/LEFT/RIGHT/ FULL JOIN (sesuai DBMS).
3. Menghitung metrik menggunakan agregat (SUM, AVG, COUNT, MIN, MAX) dan GROUP BY.
4. Menggunakan HAVING untuk memfilter agregat.
5. Menggunakan Common Table Expressions (CTE) dan subquery untuk struktur query yang jelas.
6. Memakai window functions (ROW_NUMBER, RANK, PARTITION BY) untuk analisis lanjutan.
7. Mengimpor CSV ke SQLite/MySQL/Postgres dan menyiapkan environment lokal.
8. Mengambil insight sederhana dan membuat laporan/README yang rapi.

---

## ✅ Prasyarat

* Pengetahuan dasar command line (terminal)
* Git dan akun GitHub
* Python (opsional) untuk mengotomasi import/analisis
* Editor teks (VSCode / lainya)

---

## 📁 Struktur repository (template)

```
sql-for-data/
├─ README.md
├─ dataset/                  # CSV dataset yang digunakan (tidak disertakan bila lisensi melarang)
│  └─ carsales.csv
├─ sql/
│  ├─ sqlite_init.sql        # schema + sample inserts untuk sqlite
│  ├─ mysql_init.sql         # schema compatible with MySQL
│  ├─ postgres_init.sql      # schema compatible with Postgres
│  ├─ queries/
│  │  ├─ 01_select_basic.sql
│  │  ├─ 02_aggregations.sql
│  │  ├─ 03_joins.sql
│  │  ├─ 04_cte_and_subqueries.sql
│  │  └─ 05_window_functions.sql
├─ notebooks/                # (opsional) Jupyter / nteract notebooks
├─ examples/                 # contoh output, screenshot, query plan
├─ exercises/                # soal latihan + expected_result (CSV)
└─ .github/                  # (opsional) workflow untuk lint/CI
```

---

## 🔧 Setup cepat

### SQLite (paling mudah, tanpa server)

1. Install sqlite (sudah tersedia di banyak OS). Di terminal:

```bash
# cek versi
sqlite3 --version
```

2. Buat database dan impor CSV (misal `carsales.csv`):

```bash
sqlite3 carsales.db
-- di dalam sqlite prompt:
.mode csv
.import dataset/carsales.csv carsales
.headers on
```

3. Jalankan file schema bila perlu:

```bash
sqlite3 carsales.db < sql/sqlite_init.sql
```

### MySQL / MariaDB

* Buat database, jalankan `mysql -u user -p` lalu:

```sql
CREATE DATABASE sql_for_data;
USE sql_for_data;
SOURCE path/to/sql/mysql_init.sql;
```

* Mengimpor CSV: `LOAD DATA LOCAL INFILE 'dataset/carsales.csv' INTO TABLE carsales FIELDS TERMINATED BY ',' IGNORE 1 LINES;`

### PostgreSQL

* Buat database lalu jalankan `psql -U user -d sql_for_data -f sql/postgres_init.sql`
* Untuk import CSV: `\copy carsales FROM 'dataset/carsales.csv' WITH (FORMAT csv, HEADER true);`

> Catatan: perintah `LOAD DATA` / `\copy` punya opsi keamanan pada server — sesuaikan permissions.

---

## 🧩 Contoh skema (Car Sales) — `carsales` + `customers` + `sales`

```sql
-- tabel carsales
CREATE TABLE carsales (
  id INTEGER PRIMARY KEY,
  brand TEXT,
  model TEXT,
  year INTEGER,
  price INTEGER,
  mileage INTEGER,
  fuel_type TEXT,
  is_new BOOLEAN
);

-- tabel customers
CREATE TABLE customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT,
  city TEXT
);

-- tabel sales (relasi)
CREATE TABLE sales (
  sale_id INTEGER PRIMARY KEY,
  car_id INTEGER,
  customer_id INTEGER,
  sale_date DATE,
  sale_price INTEGER,
  FOREIGN KEY (car_id) REFERENCES carsales(id),
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

---

## ✍️ Contoh query penting (dengan penjelasan singkat)

### 1) SELECT dasar

```sql
SELECT brand, model, price
FROM carsales
WHERE year >= 2020
ORDER BY price DESC
LIMIT 10;
```

### 2) Agregasi & GROUP BY

```sql
-- rata-rata harga per merk
SELECT brand, AVG(price) AS avg_price, COUNT(*) AS n
FROM carsales
GROUP BY brand
HAVING COUNT(*) >= 3
ORDER BY avg_price DESC;
```

### 3) JOIN (ambil pembelian bersama informasi customer)

```sql
SELECT s.sale_id, s.sale_date, c.name AS customer, cs.brand, cs.model, s.sale_price
FROM sales s
JOIN customers c ON s.customer_id = c.customer_id
JOIN carsales cs ON s.car_id = cs.id
WHERE s.sale_date BETWEEN '2024-01-01' AND '2024-12-31';
```

### 4) CTE dan subquery

```sql
WITH yearly_sales AS (
  SELECT strftime('%Y', sale_date) AS year, SUM(sale_price) AS total
  FROM sales
  GROUP BY year
)
SELECT * FROM yearly_sales WHERE total > 100000000;
```

### 5) Window function (Postgres / newer SQLite)

```sql
SELECT customer_id, sale_id, sale_price,
       ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY sale_date DESC) AS rn
FROM sales;

-- pilih transaksi terakhir per customer
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY sale_date DESC) rn
  FROM sales
) t WHERE rn = 1;
```

---

## 🧪 Latihan (Exercises)

1. Tampilkan 5 mobil termahal yang masih baru (`is_new = true`).
2. Hitung rata-rata `mileage` per merk.
3. Temukan 3 kota dengan jumlah pembeli terbanyak.
4. Berapa total pendapatan per tahun? (gunakan `sale_date`)
5. Tampilkan pelanggan dan jumlah pembelian lebih dari 1.

Sediakan `expected_results/` dengan CSV hasil untuk tiap soal — ini memudahkan auto-check.

---

## 📈 Project mini (ide untuk capstone)

* **Dashboard penjualan mobil:** import dataset, buat query untuk KPI (monthly revenue, top models, customer retention). Visualisasikan menggunakan Python (pandas + matplotlib) atau Data Studio.
* **Analisis pricing:** cari faktor yang mempengaruhi harga (year, mileage, brand) dan laporkan insight.

---

## 📌 Tips & Best Practices

* Gunakan `EXPLAIN` / `EXPLAIN ANALYZE` untuk memahami performance query (Postgres/MySQL).
* Tuliskan setiap langkah di README agar pembaca/reviewer paham workflow.
* Jangan commit dataset sensitif atau berlisensi ke publik — taruh instruksi download dan `dataset/.gitignore` bila perlu.

---

## 📎 Resource (tempat cari dataset)

* Kaggle, data.gov, repositories pemerintah lokal, dan portal open data kota/kementerian.

---

## 📦 Contoh commit messages yang direkomendasikan

* `chore: add sqlite init and sample dataset`
* `feat: add join and aggregation exercises`
* `docs: update README with setup instructions`


