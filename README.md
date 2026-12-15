# Air Quality in Schools 🌬️

<img width="200" height="150" alt="WindMightBooshGIF" src="https://github.com/user-attachments/assets/da4925ac-0dd8-4158-9362-3a63bdd785b6" />

 
## A sample lesson to help students with their Coursework Project.
 
A deputy principal has a small budget for ventilation. Staff say some rooms are "stuffy", but nobody knows which rooms to fix first.
 
Over three lessons, you'll clean a messy dataset, build an interactive webpage and use evidence to help them decide.
 
---
 
### Tools Used 🛠️
- Python
- Pandas
- Matplotlib
- Streamlit
 
---
 
### Lessons 📚
 
| Lesson | What you'll build | Coursework link |
|---|---|---|
| [Lesson 1 - Clean the data](Lesson%201%20-%20Clean%20the%20data.md) | `clean.py` | BR1 |
| [Lesson 2 - Charts and Filters](Lesson%202%20-%20Charts%20and%20Filters.md) | `Home.py`, with two charts and a combined filter | BR2, BR3, AR1, AR3 |
| [Lesson 3 - Form & Findings](Lesson%203%20-%20Form%20%26%20Findings.md) | A validated form and a findings page with correlation | AR2, AR3 |
 
💡**Note:** Do the lessons in order. Each one uses files from the lesson before.
 
---
 
## Getting Started 🚀
 
1. Create a folder called `air_quality`.
2. Download [classroom_air_quality_raw_v2.csv](classroom_air_quality_raw_v2.csv) and save it in the folder.
3. Open `Thonny`, go to **Tools -> Open system shell...** and type:
 
```bash
pip install pandas matplotlib streamlit
```
 
4. Start [Lesson 1](Lesson%201%20-%20Clean%20the%20data.md).
 
### 🚨 Don't open and save the CSV file in Excel, as this can change the dates.
 
---
 
## The Data 📊
 
Each row is one reading, taken during a class in one of 12 rooms. The readings cover four school weeks in November 2026.
 
| Column | Data type | What it means |
|---|---|---|
| `date` | Date | The day of the reading |
| `period` | Integer | Class period, from 1 to 6 |
| `room` | String | Room name, such as `"M11"` or `"301"` |
| `people` | Integer | Number of people in the room |
| `minutes_into_class` | Integer | Minutes since the class started |
| `windows_open` | Boolean | Were the windows open? |
| `co2_ppm` | Integer | CO₂ level, in parts per million (ppm) |
| `temperature_c` | Float | Room temperature, in °C |
| `alertness` | Integer | Class alertness, from 1 (low) to 5 (high) |
 
**The data is simulated.** It doesn't describe real rooms, classes or people.
 
**Why 1,400 ppm?** Department of Education guidance says that CO₂ levels above 1,400 to 1,500 ppm are likely to mean poor ventilation ([source](https://www.oireachtas.ie/en/debates/question/2022-01-19/802/)).
 
---
 
## Using This for Your Coursework ✍🏽
 
This project shows you the **techniques**. Your coursework must be your own work, so:
 
- ✅ Choose a different topic, based on a problem in your own school life.
- ✅ Gather or create your own data.
- ✅ Write your own code, and reference any sources you use, including AI.
- ❌ Don't use air quality as your topic, or copy this code into your project.
 
Ask yourself these questions as you plan:
 
1. **Who** has the problem, and what do they need to decide?
2. Which **filters** would help them decide? _(This links BR1 to AR3.)_
3. Which two things in your data might be **correlated**?
 
