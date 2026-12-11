# Olist E-Commerce ETL Pipeline & Data Warehouse

An end-to-end ETL solution and Data Warehouse (`Olist_TargetDB`) built with **SQL Server** and **SQL Server Integration Services (SSIS)** for the Brazilian E-Commerce (Olist) dataset. The pipeline ingests **9 raw CSV files** through **8 modular SSIS packages**, loading **569,703 validated records** across `dwh` and `etl` schemas with automated audit logging and error tracking.

---

## Tech Stack
* **Database Engine:** Microsoft SQL Server (T-SQL)
* **ETL Tool:** SQL Server Integration Services (SSIS)
* **Observability:** Custom Audit & Error Logging (`etl.Audit_Log`, `OnError` Event Handlers)

---

## How the Pipeline Solves the Business Problem

To turn Olist’s fragmented CSV exports into a reliable analytical warehouse, each layer of the pipeline addresses a specific data quality or reporting bottleneck:

* **3-Tier Parent-First Loading (`01`–`08`):** Loads independent dimensions (`Customers`, `Sellers`, `Products`, `Geolocation`) before `Orders` and child tables (`Order_Items`, `Order_Payments`, `Order_Reviews`). *Solves:* Prevents foreign-key constraint failures and isolates errors so an issue in one file does not halt the entire warehouse refresh.
* **Encoding Standardization & Null-Safe Ingestion:** Converts `UTF-8` text cleanly (`DT_WSTR` / `1252`), expands review comment widths (`255` and `4,000` characters), and converts blank fields into true `NULL`s (`Retain null values`). *Solves:* Preserves Portuguese names, avoids truncation failures on long customer reviews, and stops unshipped or canceled orders from distorting delivery metrics.
* **Cross-Source Enrichment & Deduplication:** Appends English category names via `Left Outer Merge Join` (`03_Load_Products`) and aggregates ~1M raw geolocation rows into `19,015` unique zip-code centroids (`04_Load_Geolocation`). *Solves:* Enables English category reporting without losing uncategorized products and prevents duplicate-key join explosions when mapping zip codes.
* **Pre-Calculated Delivery KPIs & Financial Precision:** Computes `Delivery_Days` and `Is_Delayed` in the ETL layer (`05_Load_Orders`), enforces `DECIMAL(10,2)` (`DT_NUMERIC(10,2)`) with `Total_Item_Value` (`06_Load_Order_Items`), and uses composite keys for payments (`07_Load_Order_Payments`). *Solves:* Standardizes SLA delay tracking across dashboards, prevents floating-point rounding errors, and accurately captures split-payment orders.
* **Automated Audit & Error Logging (`etl.Audit_Log` & `OnError`):** Logs package status, start/end timestamps, inserted row counts (`569,703` total rows), and error descriptions automatically. *Solves:* Detects silent data drops early and speeds up root-cause troubleshooting.

---

## Pipeline Architecture & Package Summary

| Tier | Package Name | Target Table | Rows Loaded | Key Transformations |
| :--- | :--- | :--- | :---: | :--- |
| **1. Dimensions** | `01_Load_Customers.dtsx` | `dwh.Customers` | 99,441 | `UTF-8` → `DT_WSTR` / `1252`, `TRIM`, `UPPER` |
| **1. Dimensions** | `02_Load_Sellers.dtsx` | `dwh.Sellers` | 3,095 | Standardized template, `Text qualifier = "` |
| **1. Dimensions** | `03_Load_Products.dtsx` | `dwh.Products` | 32,951 | `Sort` + `Left Outer Merge Join` (EN translation) |
| **1. Dimensions** | `04_Load_Geolocation.dtsx` | `dwh.Geolocation` | 19,015 | `Aggregate` (`Group By` Zip, `AVG` Lat/Lng) |
| **2. Core Header** | `05_Load_Orders.dtsx` | `dwh.Orders` | 99,441 | `DT_DBTIMESTAMP`, `Delivery_Days` & `Is_Delayed` |
| **3. Fact & Child** | `06_Load_Order_Items.dtsx` | `dwh.Order_Items` | 112,650 | `DECIMAL(10,2)` casting, `Total_Item_Value` |
| **3. Fact & Child** | `07_Load_Order_Payments.dtsx` | `dwh.Order_Payments` | 103,886 | Composite PK `(Order_ID, Payment_Sequential)` |
| **3. Fact & Child** | `08_Load_Order_Reviews.dtsx` | `dwh.Order_Reviews` | 99,224 | Expanded `NVARCHAR(255)` & `NVARCHAR(4000)` |

---

## Repository Contents (`task 4.rar`)
* **SSIS Packages:** All 8 modular `.dtsx` packages (`01` through `08`).
* **Database Backup:** `Olist_TargetDB.bacpac` (full schema + 569,703 populated records).
* **Technical Documentation:** `Olist_ETL_Packages_Documentation-v8.docx` (step-by-step build guide and troubleshooting log).

---

## How to Restore the Database (`Olist_TargetDB.bacpac`)

1. Download and extract **`task 4.rar`** to locate **`Olist_TargetDB.bacpac`**.
2. Open **SQL Server Management Studio (SSMS)** and connect to your local SQL Server instance.
3. In **Object Explorer**, right-click **Databases** and select **Import Data-tier Application...** *(or **Tasks** > **Database DevOps** > **Apply bacpac/dacpac** in newer SSMS versions)*.
4. Browse and select **`Olist_TargetDB.bacpac`**, keep the database name as **`Olist_TargetDB`**, and click **Next** > **Finish**.
