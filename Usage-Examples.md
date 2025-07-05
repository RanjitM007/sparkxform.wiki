# 🚀 Usage Examples

Here are practical examples of how to use `sparkxform` in your PySpark workflows.

---

## 🔢 Example: Assign Next ID

```python
from sparkxform import assign_next_id

df = spark.createDataFrame(
    [(None, "Alice"), (None, "Bob")],
    ["storage_id", "name"]
)

# Assign a uniform ID by referencing an external table
df_with_id = assign_next_id(
    spark,
    df,
    table_name="existing_table",
    column_name="storage_id"
)

df_with_id.show()
```

---
## ✂️ Example: Clean Strings

``` python
from sparkxform import clean_strings

df = spark.createDataFrame(
    [("   Alice  ",), ("BOB",)],
    ["name"]
)

# Strip, lowercase, and clean name column
cleaned_df = clean_strings(df, ["name"])
cleaned_df.show()

```
---
### 📅 Example: Parse Dates
```python
from sparkxform import parse_dates

df = spark.createDataFrame(
    [("01-01-2023",), ("2023/02/15",)],
    ["event_date"]
)

parsed_df = parse_dates(df, ["event_date"])
parsed_df.show()

```

----
### 🧪 Tip
These functions are designed to be composable — you can chain them together to build powerful pipelines.