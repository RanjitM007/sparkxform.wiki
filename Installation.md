# 📚 Installation Guide

This page explains how to install and set up `sparkxform` in your Python or PySpark environment.

---

## 🐍 Python Environment

Ensure you have Python **3.8+** and Apache Spark **3.x** installed.

---

## 🔧 Installation Options

### Option 1: Install via `pip` (if published to PyPI)
```bash
pip install sparkxform
```



### Install from GitHub source

```bash
git clone https://github.com/RanjitM007/sparkxform.git
cd sparkxform
pip install -e .
```

##### This will install the package in editable mode.

### 💻 Requirements
`sparkxform` requires the following:

- `pyspark >= 3.0.0`

- Python standard libraries

Dependencies are listed in the requirements.txt file.

----

##### ✅ Verifying Installation
In Python:

```python
from sparkxform import assign_next_id
```
If no errors occur, you're ready to go!
