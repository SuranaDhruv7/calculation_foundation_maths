# Students Performance Dataset (Numeric Only)

## 📌 Overview
This dataset contains student academic performance metrics across multiple subjects.  
All **categorical columns** (like gender, parental education, etc.) have been removed, leaving only **numeric data** for analysis and machine learning tasks.

The dataset is stored in **CSV format**:  
`students_performance_numeric.csv`

---

## 🖼️ Screenshot

![Screenshot](Image/pic.png)

---
## 📊 Dataset Information

### Columns:
- **Age** → Age of the student (in years)  
- **Math** → Math score (0–100)  
- **Physics** → Physics score (0–100)  
- **Chemistry** → Chemistry score (0–100)  
- **Biology** → Biology score (0–100)  
- **English** → English score (0–100)  
- **History** → History score (0–100)  
- **ComputerScience** → Computer Science score (0–100)  
- **AverageScore** → Mean of all subject scores  
- **GPA_10** → GPA scaled to 10  

### Shape:
- **Rows**: Same as original dataset (each row = 1 student)  
- **Columns**: 10 numeric features  

---

## 🔧 Usage

### Load in Python
```python
import pandas as pd

# Load dataset
data = pd.read_csv("students_performance_numeric.csv")

# Preview
print(data.head())