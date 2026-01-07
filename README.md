# deep-thought-cullture-tech-asssignment-1
Daily Clinic Inventory Micro-Audit System
Context

This system simulates the role of a Clinic Business Analyst in a small clinic pharmacy where:

Medicines are not barcoded

Sales are manually entered

Errors are small but frequent

Doctor time is extremely limited

The goal is not reconciliation, but to design a daily micro-audit routine that keeps inventory clean and staff alert.
 Objectives

Detect sales-entry mistakes early

Improve billing discipline without penalties

Prevent month-end inventory shocks

Protect doctor’s time

Time Required: 20–30 minutes per day

 Data Used (Daily Inputs)

Opening Inventory (Day Start)

Purchase Register (Invoices) – assumed audited

Sales Register (HMS) – manually entered

Closing Inventory (Day End)

DAILY CHECKLIST (Runs Every Day)
STEP 1 — High-Risk Medicine Identification (One-Time Setup)

Criteria Used

High daily sales volume

Similar / confusing names

Frequently prescribed

High probability of typing errors

High-Risk List

Medicine (Master)	Reason
Dolo 650	High volume + many name variations
Azithromycin 500	Abbreviations commonly used
Pantoprazole 40	High frequency prescriptions

Reviewed monthly, not daily.

STEP 2 — Daily Name-Variation Check (10 mins/day)

Process

Filter sales register for high-risk medicines

Group similar entered names

Compare with existing name-mapping list

Sample Mapping Table

Entered Name Variants	Mapped To (Master)
Dolo / Dolo 650 / Dolo kind	Dolo 650
Azithro 500 / Azithromycin	Azithromycin 500

Flags

New or unusual variants

Misspellings not seen earlier

Action

Add variant to mapping list

Inform billing staff to use standard master name

No penalty, only correction

STEP 3 — Daily Usage Reasonableness Check (10 mins/day)

Formula

Expected Closing Stock = Opening Stock + Purchases − Total Sales


Tolerance Rule

Acceptable deviation: ±2%

Beyond this → investigate

Sample Check

Medicine	Expected	Actual	Difference	Action
Dolo 650	1,460	1,440	−20	Review sales entries
Azithromycin 500	490	480	−10	Check recent bills
STEP 4 — Random Bill Spot Check (5–10 mins/day)

Process

Randomly select 3–5 bills involving high-risk medicines

Verify:

Medicine name matches master

Quantity appears reasonable vs prescription

Why Random

Staff never knows which bill will be checked

Encourages consistent attention

Output

Errors logged

Only correction, no punishment

📅 WEEKLY CHECKLIST (15 mins/week)
STEP 5 — Pattern Tracking

Maintain a simple Error Log

Date	Medicine	Error Type	Repeated?
Aug 1	Dolo 650	Name variant	Yes
Aug 3	Dolo 650	Wrong quantity	No

Weekly Rules

Same error ≥3 times → retraining

Errors across multiple medicines → SOP update

One-off errors → ignore after correction

STEP 6 — Doctor Escalation Rules

Doctor is involved only if:

Financial impact is material

Error pattern persists despite correction

Inventory mismatch affects patient treatment

All routine issues are handled by the Clinic Business Analyst.

What This System Achieves

Works with existing clinic data

Runs in 20–30 minutes daily

Improves staff behavior through consistency

Prevents inventory shocks before month-end

Fully protects doctor’s time
This system can be implemented immediately, with zero software changes.

Suggested Repo Structure
clinic-inventory-micro-audit/

README.md
sample-data/
opening_inventory.csv
purchase_register.csv
sales_register.csv
closing_inventory.csv

 error-log/
     weekly_error_log.xlsx

