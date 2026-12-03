🏋️ Smart Gym Workout & Diet Planner

Automated Metabolic Profiling, Macro-Nutrient Optimization & Dynamic Workout Split Generator

A terminal-based Python application built for Computational Thinking and Programming (2026CSAE100) at Bennett University. It turns a user's basic biometrics and weekly gym availability into a personalised calorie target, macro-nutrient plan, meal-by-meal breakdown and weekly workout split, and stores everything persistently in a CSV database.

📌 Problem Statement

Generic gym plans don't adapt to individual age, gender, weight, height, weekly gym availability or physique goals. Working out calorie and macro targets by hand means applying metabolic formulas manually, which often leads to calculation errors and people abandoning their routines.

This project automates that process for:

University students and faculty managing fitness around tight academic schedules
Gym beginners who need a structured split and baseline calorie targets
Fitness trainers who need a quick tool to build diet frameworks for clients
✨ Features
BMR & TDEE calculation using the clinically validated Mifflin-St Jeor equation
Goal-based calorie adjustment for Weight Loss, Muscle Gain or Maintenance
Adaptive macro split (protein / carbs / fats), tuned further for Heavy Weight Lifting or Cardio & Endurance focus
Meal-by-meal breakdown of calories and macros (Breakfast, Lunch, Pre/Post-Workout Snack, Dinner)
Dynamic workout split generator mapping 1–7 gym days to Full Body, Push/Pull/Legs, Upper/Lower or Hybrid routines
Persistent profiles in permanent.csv with non-destructive create, lookup and update (upsert), so returning users don't create duplicate records
Formatted .txt milestone reports exported per user
Optional Matplotlib pie charts of macro distribution
Crash-proof input handling with bounded validation and try-except loops
Interactive CLI menu connecting all workflows
🧮 How It Works
1. Mifflin-St Jeor BMR
Gender	Formula
Male	BMR = (10 × weight_kg) + (6.25 × height_cm) − (5 × age) + 5
Female	BMR = (10 × weight_kg) + (6.25 × height_cm) − (5 × age) − 161
2. TDEE (activity multiplier by weekly gym days)
Gym days / week	Multiplier
1–2	1.2
3–4	1.375
5–6	1.55
7	1.725
3. Goal adjustment and base macro split
Goal	Calories	Protein / Carbs / Fats
Weight Loss (Deficit)	TDEE − 400 kcal	40% / 35% / 25%
Muscle Gain (Surplus)	TDEE + 300 kcal	30% / 45% / 25%
Maintenance	TDEE	25% / 50% / 25%

Training focus tuning: Heavy Weight Lifting adds +5% protein (−5% fats); Cardio & Endurance adds +5% carbs (−5% fats); Balanced Training keeps the base ratios.

Gram conversion: Protein and carbs ÷ 4 kcal/g, fats ÷ 9 kcal/g.

Meal distribution: Breakfast 30% · Lunch 35% · Pre/Post-Workout Snack 15% · Dinner 20%

4. Weekly workout split
Days / week	Assigned program
1–2	Full Body Conditioning / Maintenance
3	Classic Push / Pull / Legs (PPL)
4	Upper / Lower Hypertrophy Split
5	Hybrid Upper/Lower + PPL
6–7	High-Volume PPL (2× frequency) with optional active recovery day
🧩 System Architecture (7 Modules)
#	Module	Responsibility
1	Caloric Profile Calculator	BMR and TDEE computation
2	Dynamic Workout Split Generator	Maps 1–7 gym days to a routine
3	CSV Profile Storage	Create, lookup and update records in permanent.csv
4	Workout Goal Customizer	Calorie shifts and macro tuning per goal and focus
5	Metric Input Validator	Range checks and exception handling
6	Progress & Goal Reporter	.txt reports and optional macro charts
7	Central Navigation System	Interactive CLI menu

Input validation limits: age 14–90 · weight 30–250 kg · height 120–230 cm · gym days 1–7

📁 Project Structure
.
├── main.py                 # Complete 7-module application
├── permanent.csv           # Persistent user profile database
├── requirements.txt        # Optional dependency (matplotlib)
├── README.md
└── fitness_reports/        # Generated .txt reports
    └── S26CSEU2937_fitness_report.txt
🚀 Getting Started
Prerequisites
Python 3.8 or higher
matplotlib (optional, only needed for macro pie charts)
Installation and run
bash
# 1. Clone the repository
git clone <your-repo-url>
cd <your-repo-folder>

# 2. (Optional) install the charting dependency
pip install -r requirements.txt

# 3. Run the application
python main.py

If Matplotlib isn't installed, the app still runs normally and simply skips chart generation.

📊 Sample Output

For a 19-year-old male, 70 kg, 175 cm, training 4 days/week, aiming for Muscle Gain with Heavy Weight Lifting focus:

FITNESS PROFILE SUMMARY: Prasukk Jain (S26CSEU2937)
====================================================================
Goal : Muscle Gain (Surplus) [Heavy Weight Lifting]
BMR / TDEE : 1703.75 kcal / 2342.66 kcal
Target Calories : 2642.66 kcal/day
Daily Macros : Protein: 231.2g | Carbs: 297.3g | Fats: 58.7g
Meal Breakdown : Breakfast 792.8 kcal | Lunch 924.9 kcal | Snack 396.4 kcal | Dinner 528.5 kcal
SUGGESTED SPLIT : 4-Day Upper / Lower Hypertrophy Split
 * Day 1 (Upper Strength)    : Bench Press, Barbell Rows, Overhead Press, Pull-ups
 * Day 2 (Lower Strength)    : Squats, Romanian Deadlifts, Leg Extensions, Calf Raises
 * Day 3 (Upper Hypertrophy) : Incline Press, Cable Rows, Lateral Raises, Arms Superset
 * Day 4 (Lower Hypertrophy) : Front Squats/Leg Press, Hip Thrusts, Hamstring Curls, Abs
[Success] Profile saved to 'permanent.csv' & exported to 'fitness_reports/S26CSEU2937_fitness_report.txt'
🐍 Python Concepts Demonstrated
Variables and data types (int, float, str)
Conditional logic trees (if-elif-else)
while True loops with try-except ValueError for safe input
Nested dictionaries and lists of tuples
15+ modular functions with clear parameters and return values
CSV file I/O (csv.DictReader / csv.DictWriter) and formatted text report generation
Optional third-party library handling (try-except ImportError for Matplotlib)
👥 Team: Batch 106 / Section S53
Member	Enrollment No.	Role	Modules
Prasukk Jain	S26CSEU2937	Team Leader	1 & 7
Pratyush Singh	S26CSEU2889	Exercise Logic Dev	2
Daksh Sharma	S26CSEU2926	File Data Architect	3 & 6
Arnav Maheshwari	S26CSEU2935	Rules & Exceptions	5
Jayaditya Khatana	S26CSEU2936	Profile Designer	4
🔮 Future Scope
Localised Indian university mess and regional diet meal recommendations
Food item substitution database
Progressive overload weight-tracking logs across weeks
Graphical desktop or lightweight web interface
