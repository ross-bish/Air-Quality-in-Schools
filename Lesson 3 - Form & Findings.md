# Classroom Air Quality - What Should the School Do? 💡
 
Today, we’ll let users add new readings, then use **correlation** to explain what the data shows.
 
## What We’re Going to Do: 📚
1. **Build a Form**: Let a teacher log a new reading.
2. **Test the Form**: Check that bad data is rejected.
3. **Investigate Correlation**: See how CO₂ changes during a class.
4. **Write the Findings**: Tell the school what to do, using evidence.
5. **Understand the Code**: Break down the key ideas.
 
**Coursework link:** AR2 and AR3
 
---
 
## Step 1: Set Up 🗂️
 
1. Make a copy of `classroom_air_quality_clean.csv` and call it `backup.csv`. We’ll need it later!
2. Create a folder called `pages` inside `air_quality`.
3. Inside `pages`, create `1_Log_a_Reading.py` and `2_Findings.py`.
 
Streamlit turns every file in the `pages` folder into a new page in the menu. 🪄
 
---
 
## Step 2: Build the Form 🏗️
 
Add this code to `1_Log_a_Reading.py`:
 
```python
import pandas as pd
import streamlit as st
 
FILE = "classroom_air_quality_clean.csv"
 
# Get the list of rooms from the data
df = pd.read_csv(FILE)
rooms = sorted(df["room"].unique())
 
 
def find_errors(people, minutes, co2, temperature):
    """Return a list of error messages. An empty list means the data is valid."""
    errors = []
    if people < 1 or people > 28:
        errors.append("People must be from 1 to 28.")
    if minutes < 0 or minutes > 60:
        errors.append("Minutes into class must be from 0 to 60.")
    if co2 < 350 or co2 > 5000:
        errors.append("CO2 must be from 350 to 5,000 ppm. Check the monitor.")
    if temperature < 5 or temperature > 35:
        errors.append("Temperature must be from 5 to 35 °C.")
    return errors
 
 
st.title("Log a reading")
 
# Nothing is sent until the user presses the button
with st.form("reading_form"):
    day = st.date_input("Date")                                      # Date
    period = st.selectbox("Period", [1, 2, 3, 4, 5, 6])              # Integer
    room = st.selectbox("Room", rooms)                               # String
    people = st.number_input("People in the room", value=20)         # Integer
    minutes = st.number_input("Minutes into class", value=30)        # Integer
    windows = st.checkbox("Windows open")                            # Boolean
    co2 = st.number_input("CO2 (ppm)", value=800)                    # Integer
    temperature = st.number_input("Temperature (°C)", value=20.0)    # Float
    alertness = st.slider("Class alertness", 1, 5, 3)                # Integer
    submitted = st.form_submit_button("Save reading")
 
if submitted:
    errors = find_errors(people, minutes, co2, temperature)
 
    if len(errors) > 0:
        for message in errors:
            st.error(message)                                        # Red box
    else:
        # The values must be in the same order as the columns in the CSV
        row = [day, period, room, people, minutes, windows, co2, temperature, alertness]
        new_reading = pd.DataFrame([row])
 
        # mode="a" means append: add to the end without deleting anything
        new_reading.to_csv(FILE, mode="a", header=False, index=False)
        st.success("Reading saved for room " + room)                 # Green box
```
 
Start your app the same way as before, then choose **Log a Reading** from the menu:
 
```bash
python -m streamlit run Home.py
```
 
---
 
## Step 3: Test the Form 🧪
 
Test values on **both sides** of each limit. This is called **boundary testing**.
 
| Field | Should be saved | Should be rejected |
|---|---|---|
| People | 1 and 28 | 0 and 29 |
| Minutes into class | 0 and 60 | -1 and 61 |
| CO₂ (ppm) | 350 and 5000 | 349 and 5001 |
| Temperature (°C) | 5.0 and 35.0 | 4.9 and 35.1 |
 
After you save a reading, go back to **Home**. Has the number of readings gone up?
 
### 🚨 Important 🚨
Your test readings are now in your data! Before Step 4, delete `classroom_air_quality_clean.csv` and rename `backup.csv` to replace it.
 
---
 
## Step 4: Investigate Correlation 📈
 
**Predict first!** ✏️ Sketch what you think happens to CO₂ as a class goes on. Draw one line for windows open and one for windows closed.
 
Now add this code to `2_Findings.py`:
 
```python
import pandas as pd
import matplotlib.pyplot as plt
import streamlit as st
 
df = pd.read_csv("classroom_air_quality_clean.csv")
 
st.title("What does the data show?")
 
# Let the user compare windows open and closed
windows = st.radio("Windows", ["All", "Open", "Closed"])
if windows == "Open":
    df = df[df["windows_open"] == True]
elif windows == "Closed":
    df = df[df["windows_open"] == False]
 
# Scatter plot: one dot for every reading
fig = plt.figure(figsize=(10, 5))
plt.scatter(df["minutes_into_class"], df["co2_ppm"], color="skyblue")
plt.title("CO2 and Time in Class")
plt.xlabel("Minutes into class")
plt.ylabel("CO2 (ppm)")
st.pyplot(fig)
 
# Calculate the correlation, r
r = df["minutes_into_class"].corr(df["co2_ppm"])
st.write(f"Correlation: r = {r:.2f}")            # .2f means 2 decimal places
```
 
### ✅ Check Your Results
With **All** chosen, you should get **r = 0.70**. Copy this table and fill in the rest:
 
| Windows | r |
|---|---|
| All | 0.70 |
| Open | |
| Closed | |
 
What does the difference tell you? 🤔

---
### How to Describe a Correlation 🤓

Use these five steps:

1. **Direction**: Is it positive or negative?
2. **Strength**: Is it weak, moderate or strong? Always give the value of `r`.
3. **Meaning**: What happens, in plain English?
4. **Reason**: What could explain it?
5. **Caution**: What can't we be sure of?

**Example:** A school canteen compares the outdoor temperature with the number of hot meals sold each day, and gets `r = -0.72`. _(These numbers are made up.)_

| Step | Example |
|---|---|
| Direction and strength | There is a strong negative correlation between outdoor temperature and hot meals sold (r = -0.72). |
| Meaning | On warmer days, the canteen tends to sell fewer hot meals. |
| Reason | Students may prefer cold food when the weather is warm. |
| Caution | This doesn't prove that temperature is the cause. Other things, such as the menu, could also affect sales. |

**Your turn:** ✍🏽 Use the five steps to describe the correlation between minutes into class and CO₂. Then compare windows open with windows closed.

💡**Note:** `r` tells you how closely the points follow a straight line. It **doesn't** tell you how quickly CO₂ rises. To show that, compare the average CO₂ early and late in a class.
 
---
 
## Step 5: Write the Findings ✍🏽
 
Add **three** findings to the end of `2_Findings.py`. 
At least **one** finding should describe a correlation, using the five steps above.
Complete the sentences in your own words:

```python
st.header("Finding 1")
st.write("**Claim:** In this simulated dataset, ...")
st.write("**Evidence:** ... of ... readings show ...")
st.write("**Recommendation:** The school should ..., because ...")
```
 
<details>
    <summary>👀 Help Here </summary>
 
Try to answer one of these in each finding:
1. Which room should be fixed first? Use your filter from Lesson 2 to get the evidence.
2. In which rooms would opening the windows be enough?
3. Are some periods worse than others? What might explain it?
 
</details>
 
---
 
## Step 6: Understanding the Code 🔍
 
### 1. **Validation** 🛡️
- `find_errors` checks every value and collects **all** the problems, so the user can fix them in one go.
- If the list is empty, the reading is safe to save.
 
### 2. **Saving Data** 💾
- `mode="a"` **appends** the new row to the end of the file.
- `header=False` stops the column names from being written again.
 
### 3. **What is `r`?** 📐
- `r` is the correlation coefficient:
  - a number from −1 to 1 that tells you how closely two sets of values follow a straight line.
-  `r` is always between -1 and 1.
- Close to **1**: both values go up together.
- Close to **-1**: one goes up as the other goes down.
- Close to **0**: there's no clear straight-line pattern.
 
### 4. **Two Rules for Correlation** ⚠️
- **Don't filter by CO₂ first.** Keeping only the high readings changes the pattern and gives a misleading `r`.
- **Correlation isn't causation.** Two things can change together because of something else.
 
---
 
## Challenges ⚔️
 
1. **No Time Travel**
   Stop users from entering a date in the future.
   - Hint: `from datetime import date`, then compare `day` with `date.today()`.
 
2. **More Correlations**
   Let the user choose what goes on the x-axis: minutes, people or temperature. Which has the strongest correlation with CO₂?
 
3. **Data Detective** 🕵️
   Room 103 is over the limit **more** often with its windows open than closed. Do open windows make it worse?
   - Hint: Compare the average `minutes_into_class` for each group.
 
---
 
## Summary 📝
 
In this lesson, you:
- Built a form that checks data before saving it.
- Used boundary testing to find mistakes.
- Calculated and compared correlations.
- Turned your results into recommendations.
 
**Before you go:** Does your app answer the problem from Lesson 1? What can simulated data **not** tell us? 🤔
 
