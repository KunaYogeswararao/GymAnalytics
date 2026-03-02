🏋️‍♂️ Step-by-Step Procedure to Create the Gym Analytics Dashboard in Power BI
STEP 1: Open Power BI Desktop
Launch Power BI Desktop
Click Blank Report
STEP 2: Import the Dataset
Go to Home → Get Data
Select Text/CSV
Choose the Gym Dataset CSV file
Click Load
STEP 3: Verify Data Types
Check numeric columns:
Age
avg_time_in_gym
avg_sleep_hours
water_intake_liters
steps
calories_burned
Ensure birthday is set to Date
STEP 4: Create Required Measures (Modeling → New Measure)
Total Members = DISTINCTCOUNT('Gym Dataset'[j])
Average Age = AVERAGE('Gym Dataset'[Age])
Avg Sleep Hours = AVERAGE('Gym Dataset'[sleep_hours])
Avg Time in Gym = AVERAGE('Gym Dataset'[avg_time_in_gym])
Avg Water Intake = AVERAGE('Gym Dataset'[water_intake_liters])
Avg Visits per Week = AVERAGE('Gym Dataset'[visit_per_week])
Avg Active Minutes = AVERAGE('Gym Dataset'[active_minutes])
STEP 5: Create Calculated Columns for Day Analysis
Day Name
Day Name = FORMAT('Gym Dataset'[birthday], "dddd")
Day Number (for sorting)
Day Number = WEEKDAY('Gym Dataset'[birthday], 2)
Sort Day Name → Sort by Day Number
STEP 6: Create KPI / Card Visuals (Top Section)
Add Card visuals for:
Total Members
Average Age
Avg Sleep Hours
Avg Time in Gym
Avg Water Intake
Steps
Insert → Card
Drag corresponding measure into Values
Align cards horizontally
STEP 7: Create Donut Chart – Total Members by Gender
Insert Donut Chart
Legend → gender
Values → Total Members
Title → Total Members by Gender
STEP 8: Create Bar Chart – Members by Subscription Type
Insert Clustered Column Chart
X-Axis → abonoment_type
Values → Total Members
Title → Members by Subscription Type
STEP 9: Create Bar Chart – Mood Count by Mood
Insert Bar Chart
Y-Axis → mood
Values → Mood Count
Title → Mood Count by Mood
STEP 10: Create Column Chart – Avg Time in Gym by Gender
Insert Clustered Column Chart
X-Axis → gender
Values → Avg Time in Gym
Title → Avg Time in Gym by Gender
STEP 11: Create Line Chart – Total Members by Day Name
Insert Line Chart
X-Axis → Day Name
Y-Axis → Total Members
Title → Total Members by Day
STEP 12: Create Stacked Column Chart – Members by Subscription Type and Gender
Insert Stacked Column Chart
X-Axis → abonoment_type
Legend → gender
Values → Total Members
Title → Members by Subscription Type and Gender
STEP 13: Create Column Chart – Members by Mood and Group Lesson
Insert Column Chart
X-Axis → mood
Legend → attend_group_lesson
Values → Total Members
Title → Members by Mood and Group Lesson
STEP 14: Create Column Chart – Avg Visits per Week by Gender
Insert Column Chart
X-Axis → gender
Values → Avg Visits per Week
Title → Avg Visits per Week by Gender
STEP 15: Create Scatter Plot – Avg Active Minutes
Insert Scatter Chart
X-Axis → avg_time_in_gym
Y-Axis → active_minutes
Legend → gender
Title → Avg Active Minutes Analysis
STEP 16: Add Slicers (Filters Panel)
Add Slicer visuals for:
gender
abonoment_type
mood
birthday
Place slicers inside a filter panel area.
STEP 17: Arrange Layout & Formatting
KPIs at the top
Charts in grid layout
Filters on right side
Use consistent colors and fonts
Add dashboard title:
GYM ANALYTICS DASHBOARD
STEP 18: Validate Interactivity
Check slicers affect all visuals
Verify values and totals
Ensure sorting is correct
STEP 19: Save and Publish
Save the report
Publish to Power BI Service (optional)
Export or share as needed
