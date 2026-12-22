# Classroom Air Quality - Can We Trust This Data? 🧹
 
Today, we’ll learn how to find and fix errors in a dataset using **Pandas**.
 
**The problem:** A deputy principal has a small budget for ventilation. Staff say some rooms are “stuffy”, but nobody knows which rooms to fix first. Over three lessons, we’ll build an app to help them decide.
 
💡**Note:** This data is **simulated**. It's a class example, so your own coursework needs its own topic and its own code.
 
## What We’re Going to Do: 📚
1. **Define the Problem**: Decide who we are helping and what they need to know.
2. **Set Up the Project**: Create the folder and install what we need.
3. **Inspect the Data**: Find the errors *before* we fix any.
4. **Clean the Data**: Fix the errors one step at a time.
5. **Understand the Code**: Break down the key ideas.
 
**Coursework link:** BR1
 
---
 
## Step 1: Define the Problem 🎯
 
Copy and complete this sentence:
 
> A ________ needs to decide ________, but can't see ________.
 
Then list three things you would like to **filter** by to help them decide _(e.g. room)_. We’ll build these filters in Lesson 2.
 
---
 
## Step 2: Set Up the Project 🗃️
 
Open `Thonny`, then go to **Tools -> Open system shell...** and type:
 
```bash
pip install pandas matplotlib streamlit
```
 
By the end of the three lessons, your folder will look like this:
 
```
air_quality/
├── classroom_air_quality_raw_v2.csv    # The messy data
├── classroom_air_quality_clean.csv     # Created today
├── clean.py                            # Created today
├── Home.py                             # Lesson 2
└── pages/
    ├── 1_Log_a_Reading.py              # Lesson 3
    └── 2_Findings.py                   # Lesson 3
```
 
For now, create the `air_quality` folder, add the raw CSV file, and create `clean.py`.
 
---
 
## Step 3: Inspect the Data 🔍
 
Add this code to `clean.py` and run it:
 
```python
import pandas as pd
 
# Load the raw data
df = pd.read_csv("classroom_air_quality_raw_v2.csv")
 
print(len(df))                                   # How many rows?
print(df.dtypes)                                 # What type is each column?
print(df["date"].unique())                       # Any odd date formats?
print(df["room"].unique())                       # Any odd room names?
print(df["windows_open"].unique())               # Any odd yes/no values?
print(df["co2_ppm"].min(), df["co2_ppm"].max())  # Any impossible values?
print(df.duplicated().sum())                     # How many repeated rows?
print(df.isna().sum())                           # Any blanks?
```
 
**🔎Error hunt:** With a partner, find as many types of error as you can. Don't fix anything yet!
 
<details>
    <summary>👀 Help Here </summary>
 
There are **six** types of error to find:
1. Room names written in different ways
2. Dates in two different formats _(look at the output of `df["date"].unique()`)_
3. Yes/no values with different capitals
4. Repeated rows
5. CO₂ values that can't be real
6. Missing alertness scores
 
</details>
 
---
 
## Step 4: Clean the Data 🧑🏽‍💻
 
Add this code to the end of `clean.py`:
 
```python
# 1. Remove repeated rows
df = df.drop_duplicates()
print("After duplicates:", len(df))
 
# 2. Fix the room names
df["room"] = df["room"].str.strip()              # Remove extra spaces
df["room"] = df["room"].str.title()              # "m11" becomes "M11"
df["room"] = df["room"].replace("Lab3", "Lab 3")
print("Rooms:", df["room"].nunique())            # Count the different rooms
 
# 3. Function to change dates like 02/11/2026 into 2026-11-02
def fix_date(text):
    if "/" in text:
        day, month, year = text.split("/")
        return year + "-" + month + "-" + day
    return text                                  # Already in the right format
 
df["date"] = df["date"].apply(fix_date)          # Run fix_date on every date
 
# 4. Change "Yes" and "yes" to True, and anything else to False
df["windows_open"] = df["windows_open"].str.lower() == "yes"
 
# 5. Keep only the CO2 values that are possible
df = df[(df["co2_ppm"] >= 350) & (df["co2_ppm"] <= 5000)]
print("After impossible values:", len(df))
 
# 6. Save the clean data in a new file, so the raw data is never changed
df.to_csv("classroom_air_quality_clean.csv", index=False)
```
 
### ✅ Check Your Results
 
| Check | You should have |
|---|---|
| Raw file | 304 rows |
| After removing duplicates | 300 rows |
| Different rooms | 12 |
| After removing impossible values | 298 rows |
 
💡**Note:** Leave the 4 missing alertness scores **blank**. Changing them to 0 would invent readings that never happened.
 
---
 
## Step 5: Understanding the Code 🔍
 
### 1. **Fixing Text** 🔤
- `.str` lets us use string methods on a whole column at once.
- `.strip()` removes spaces from both ends, so `"103 "` becomes `"103"`.
 
### 2. **Using `.apply()`** 🔁
- `.apply(fix_date)` runs our function once for every date in the column.
- It’s like a `for` loop that Pandas writes for us.
 
### 3. **Making Booleans** ✅
- `== "yes"` gives `True` or `False` for every row.
- Be careful: `bool("No")` is `True`! Python treats any text that isn't empty as `True`.
 
### 4. **Keeping Some Rows** 🧺
- `df[ condition ]` keeps only the rows where the condition is `True`.
- `&` means **and**. Each condition needs its own brackets.
 
---
 
## Challenges ⚔️
 
1. **Data Dictionary**
   Make a table listing every column, its data type and the values it should allow.
 
2. **Count the Windows**
   How many readings were taken with the windows open? How many with them closed?
 
3. **Error Report**
   Write a function that takes a DataFrame and prints how many duplicates, blanks and impossible CO₂ values it has.
 
---
 
## Summary 📝
 
In this lesson, you:
- Turned a problem into a decision that data can help with.
- Found six types of error in a dataset.
- Cleaned the data and saved it in a new file.
 
**Before you go:** Why should the room `"301"` be stored as text and not as a number? 🤔
 
