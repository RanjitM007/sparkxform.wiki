# 🔢 API Reference

This section documents the core functions available in `sparkxform`.

---

## 📌 `assign_next_id(spark, df, table_name, column_name)`

**Description:**  
Assigns a uniform incremental ID to all rows in a DataFrame by querying the max value of `column_name` from a Hive/Spark SQL table.

**Parameters:**
| Name         | Type    | Description                                  |
|--------------|---------|----------------------------------------------|
| `spark`      | SparkSession | Active Spark session                      |
| `df`         | DataFrame     | The DataFrame to modify                   |
| `table_name` | str          | Table to fetch max ID from                |
| `column_name`| str          | Target column to assign ID to            |

**Returns:**  
`DataFrame` with new or updated ID column.

---

## ✂️ `clean_strings(df, columns: List[str])`

**Description:**  
Trims whitespace and lowercases text in the specified string columns.

**Returns:**  
`DataFrame` with cleaned columns.

---

## 📅 `parse_dates(df, columns: List[str])`

**Description:**  
Parses and standardizes date columns into a consistent format (`yyyy-MM-dd` by default).

**Returns:**  
`DataFrame` with converted date columns.

---

## 🧹 `drop_nulls(df, subset: List[str])`

**Description:**  
Drops rows with null values in specified columns.

**Returns:**  
`DataFrame` without nulls in key columns.

---

## 🔁 `rename_columns(df, rename_map: Dict[str, str])`

**Description:**  
Renames DataFrame columns based on the given mapping.

**Returns:**  
`DataFrame` with new column names.
