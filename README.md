# NZ Health Waitlist Analysis

## What question did I ask?
Which NZ regions and specialties have the worst First Specialist Assessment 
(FSA) waitlist performance, and are Māori and Pacific patients 
disproportionately affected?

## Key findings
- Nationally, the % of patients waiting over 120 days has been trending 
  upward since 2015, with a sharp spike during COVID-19 in 2020–2021
- Te Waipounamu (South Island) has the highest % of patients 
  waiting over 120 days of all four regions
- Orthopaedics (56.5%) and Ear, Nose & Throat (52.7%) are the 
  worst-performing specialties — over half of patients breach the 
  4-month target
- Pacific and Māori patients wait significantly longer than 
  European/Other patients for elective procedures — Pacific patients 
  wait at the highest rate (45.9%) compared to European/Other (34.2%), 
  an 11.7 percentage point gap indicating a systemic health equity issue
## Clinical context
Long wait times in orthopaedics mean patients live with chronic pain and 
declining mobility while queuing for assessment. Delays in ENT and 
ophthalmology carry risks of permanent hearing and vision loss. 
These are not abstract statistics — they represent measurable harm 
to patients.

## Data source
Te Whatu Ora | Health New Zealand — Waitlist Detailed Data Extract  
FSA Waitlist and Elective Waitlist, July 2015 to June 2025  
[tewhatuora.govt.nz](https://www.tewhatuora.govt.nz)

## Tools used
Python · pandas · matplotlib · Jupyter Notebook · VS Code

## Files
- `analysis.ipynb` — full analysis notebook with code and charts
- `data/` — source data from Te Whatu Ora
- `images/` — national_trend.png, regional_comparison.png, 
  specialty_breakdown.png, ethnicity_equity.png