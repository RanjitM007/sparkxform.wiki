# 📦 Features of sparkxform

`sparkxform` provides modular PySpark transformation utilities designed for ETL and data preprocessing workflows.

---

## 🔧 Core Transformation Utilities

| Function           | Description                                                  |
|--------------------|--------------------------------------------------------------|
| `assign_next_id`   | Assigns a uniform incremental ID to all rows in a DataFrame  |
| `clean_strings`    | Trims and lowercases string columns                          |
| `parse_dates`      | Standardizes date formats in given columns                   |
| `drop_nulls`       | Drops rows with null values in specified columns             |
| `rename_columns`   | Renames DataFrame columns based on a mapping dictionary      |

---

## ⚙️ Integration

- Works seamlessly with **SparkSession**
- Can be integrated with **Delta Lake**, **Hive**, or **S3-based data lakes**
- Designed to be **extensible** with your own transformation plugins

---

## 📈 Use Cases

- Data ingestion pipelines
- Feature engineering
- Batch ID tracking
- Migration scripts
