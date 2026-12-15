# Classroom Air Quality - Which Rooms Are the Problem? 📊
 
In this lesson, we’ll learn how to use **Streamlit** to show our data on a webpage and filter it.
 
## What We’re Going to Do: 📚
1. **Start the App**: Create a webpage using only Python.
2. **Add Charts**: Show which rooms and periods are worst.
3. **Build a Filter**: Combine several conditions to find problem readings.
4. **Test the Filter**: Check that the results are correct.
5. **Understand the Code**: Break down the key ideas.
 
**Coursework link:** BR2, BR3, AR1 and AR3
 
---
 
## What is Streamlit? 🪄
 
[**Streamlit**](https://streamlit.io/) is a Python library for building data webpages.
 
In Flask, we needed routes and HTML templates. In Streamlit, we write Python and it builds the page for us.
 
---
 
## Step 1: Start the App 🚀
 
Create a new file called `Home.py` in your `air_quality` folder:
 
```python
import pandas as pd
import matplotlib.pyplot as plt
import streamlit as st
 
# Load the clean data from Lesson 1
df = pd.read_csv("classroom_air_quality_clean.csv")
 
# True if a reading is over the limit, otherwise False
df["high"] = df["co2_ppm"] > 1400
 
st.title("Which rooms need fresh air first?")
st.write("Readings over 1,400 ppm suggest poor ventilation. All data is simulated.")
```
 
Streamlit doesn't start with the green **Run** button. Instead:
 
1. Go to **Tools -> Open system shell...** in `Thonny`.
2. Use `cd` to move into your `air_quality` folder.
3. Type:
 
```bash
python -m streamlit run Home.py
```
 
Your browser should open at `http://localhost:8501`. When you change your code, save it and refresh the page.
 
### 🚨Troubleshoot 🚨
 
<details>
    <summary>👀 Help Here </summary>
 
- **It asks for an email address:** Leave it blank and press **Enter**.
- **“No module named streamlit”:** Run `pip install streamlit` in the same system shell.
- **“File does not exist: Home.py”:** You are in the wrong folder. Use `cd` to move into `air_quality`.
- **The port is already in use:** Choose a different one:
 
```bash
python -m streamlit run Home.py --server.port 8502
```
 
</details>
 
---
 
## Step 2: Add Two Charts 🖼️
 
Add this code to the end of `Home.py`:
 
```python
# Bar chart: percentage of readings over the limit in each room
percent_high = df.groupby("room")["high"].mean() * 100
 
fig = plt.figure(figsize=(10, 5))
plt.bar(percent_high.index, percent_high.values, color="skyblue")
plt.title("Readings Over 1,400 ppm by Room")
plt.xlabel("Room")
plt.ylabel("Readings over the limit (%)")
st.pyplot(fig)                                   # Show the chart on the webpage
 
# Line chart: average CO2 in each period
average_co2 = df.groupby("period")["co2_ppm"].mean()
 
fig = plt.figure(figsize=(10, 5))
plt.plot(average_co2.index, average_co2.values, marker="o", color="orange")
plt.title("Average CO2 by Period")
plt.xlabel("Period")
plt.ylabel("CO2 (ppm)")
st.pyplot(fig)
```
 
**Your turn:** Use `st.write()` to add one sentence under each chart. A busy deputy principal should understand it without looking at the graph.
 
---
 
## Step 3: Build the Filter 🏗️
 
**Plan first!** ✏️ Write your filter in pseudocode before you look at the code. What happens if the user doesn't want to choose a room?
 
Now add this code to the end of `Home.py`:
 
```python
def filter_readings(data, room, windows, min_people, limit):
    """Return only the readings that match every choice."""
    if room != "All":
        data = data[data["room"] == room]
 
    if windows == "Open":
        data = data[data["windows_open"] == True]
    elif windows == "Closed":
        data = data[data["windows_open"] == False]
 
    data = data[data["people"] >= min_people]
    data = data[data["co2_ppm"] > limit]
    return data
 
 
st.header("Find problem readings")
 
# Get the user's choices
room = st.selectbox("Room", ["All"] + sorted(df["room"].unique()))
windows = st.selectbox("Windows", ["All", "Open", "Closed"])
min_people = st.slider("Minimum people", 1, 28, 1)            # lowest, highest, start
limit = st.slider("CO2 above (ppm)", 400, 2400, 400, step=50)
 
# Run the filter and show the results
results = filter_readings(df, room, windows, min_people, limit)
 
if len(results) == 0:
    st.warning("No readings match. Try fewer filters.")
else:
    st.write(len(results), "readings match")
    st.dataframe(results)
```
 
---
 
## Step 4: Test the Filter 🧪
 
Leave every other choice at its starting value. Do you get the expected result?
 
| Filters | Expected readings |
|---|---|
| Room 103 | 25 |
| Room 103, windows closed | 16 |
| Windows open, at least 20 people | 92 |
| Windows open, at least 20 people, above 1,400 ppm | 7 |
| Room 110, above 1,400 ppm | Warning message |
 
**Think:** Look at the 7 readings in the fourth test. What do you notice about the rooms? 🤔
 
---
 
## Step 5: Understanding the Code 🔍
 
### 1. **Averages of True and False** 🧮
- Python counts `True` as 1 and `False` as 0.
- So the mean of the `high` column is the fraction of readings over the limit. We multiply by 100 to get a percentage.
 
### 2. **Grouping Data** 🗂️
- `df.groupby("room")` puts the rows into groups, one for each room.
- `["high"].mean()` finds the average of each group.
 
### 3. **How the Filter Works** 🔻
- Each step makes `data` smaller, and passes what's left to the next step.
- A reading must pass **every** step to stay in, so the choices are joined by **and**.
 
### 4. **How Streamlit Updates** 🔄
- When a user changes a choice, Streamlit runs the whole program again from top to bottom.
- This is why we don't need a loop or a button.
 
💡**Note:** Streamlit tables have a search box built in, but the coursework brief asks you to **develop** your own search or filter algorithm.
 
---
 
## Challenges ⚔️
 
1. **Filter by Period**
   Add a period filter. You will need a new parameter, a new `if` and a new `selectbox`.
   - Test it: Period 6, windows closed, above 1,400 ppm should give **9** readings.
 
2. **Show the Percentage**
   Show what percentage of all the readings match the filter.
 
3. **Add a Date Filter**
   Research `st.date_input` and let the user choose a start date and an end date.
 
---
 
## Summary 📝
 
In this lesson, you:
- Built a webpage using only Python.
- Displayed a bar chart and a line chart.
- Wrote and tested a filter that combines several conditions.
 
**Before you go:** Which filter helps the deputy principal most? Why? 🤔
 
