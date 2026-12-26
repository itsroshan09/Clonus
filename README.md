# Clonus · Digital health twin

A Django prototype for exploring how changes to a fictional profile affect a rule-based score. The dashboard pairs the score with reasons and lifestyle suggestions so users can trace a change back to the input.

**Python · Django · SQLite**

## Why I built this

I wanted someone changing a fictional daily routine to see which input changed the dashboard and why. A single score hides that information. Clonus keeps the reasons alongside the score and computes suggestions separately, so a user can inspect the logic behind each output.

## How it works

| Source | Responsibility |
| --- | --- |
| [twin_app/urls.py](twin_app/urls.py) | Maps registration, dashboard and profile update routes. |
| [twin_app/models.py](twin_app/models.py) | Stores profile fields in `PatientProfile`. |
| [twin_app/views.py](twin_app/views.py) | Handles registration and updates, then prepares dashboard responses. |
| [twin_app/health_logic.py](twin_app/health_logic.py) | Starts at 100, applies rule-based deductions and returns reasons and tips. |

## Design decisions and trade-offs

`PatientProfile` stores the original measurements. The views decode form submissions from JSON, save the profile and call Python functions for the dashboard. Keeping calculations in `health_logic.py` means a rule can be checked without clicking through the interface.

The scoring function starts at 100 and clamps the result at zero. A separate recommendation function uses its own conditions. The distinction is visible when a profile triggers a suggestion without a score deduction.

## Example experiment

Compare two fictional profiles with identical inputs except for step count. The step rule is a useful example because the score threshold and the suggestion threshold differ. These values describe the software only and carry no medical recommendation.

## Local setup

### 1. Get the source

```sh
git clone https://github.com/itsroshan09/Clonus.git
cd Clonus
```

### 2. Isolate the Python environment

Use a fresh virtual environment with Python 3.10. In a disposable working copy, point the SQLite database in `clonus_project/settings.py` at a new local file so the demo starts without existing records.

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux run `python3.10 -m venv .venv` and `source .venv/bin/activate`. Set the SQLite `NAME` to `BASE_DIR / "demo.sqlite3"` in your local settings and keep that file out of version control.

### 3. Install and initialize

```sh
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py runserver
```

Open [localhost:8000](http://127.0.0.1:8000/) and use synthetic records. The dependency versions are listed in [requirements.txt](requirements.txt).

### 4. Prepare test data

Open `/register/` and use an invented name and a unique address such as `demo@example.invalid`. Record the baseline values before making edits. The update route uses `/update/<profile_id>/`.

## Walkthrough

Open `/register/` and enter a fictional profile. Find it under `/dashboard/`, record the score and edit one value at a time. Compare the explanation with the relevant condition in `calculate_health_score`.

## What to verify

These are manual checks for a local build.

| Scenario | What to inspect |
| --- | --- |
| Change only steps from 4,999 to 5,000 | The 15-point step deduction stops applying. A suggestion can remain because it uses 7,500. |
| Change sleep from 5.9 to 6 hours | The rule switches from a 20-point deduction to a 10-point deduction. |
| Edit one profile | Confirm the same profile ID is updated and the dashboard reflects the new values. |

## What I would improve next

Add boundary tests for each rule, version the rule set and store dated observations separately from identity. That would make it possible to distinguish a change in inputs from a change in the calculation. Any real health application would also need clinical validation and stronger privacy controls.

## Interpretation

The score is a demonstration of hand-written rules. It has no established clinical validity. Use only synthetic profiles and keep the development server local.

## Team TechTogether

Roshan Patil (team lead), Neha Chandele, Shreya Nikam and Bhagyashree Mistari.

## Screenshots

**1. Main Landing Page**
<img width="1975" height="4300" alt="screencapture-127-0-0-1-8000-2025-10-05-19_54_47" src="https://github.com/user-attachments/assets/9e7a1af9-7345-41a0-b680-032ef5d4291a" />


**2. Multi-Step Registration Form**
<img width="675" height="917" alt="image" src="https://github.com/user-attachments/assets/bc7ff127-5451-4461-a317-b59467df14ae" />


**3. Personalized Health Dashboard**
<img width="1919" height="1778" alt="screencapture-127-0-0-1-8000-dashboard-7-2025-10-05-19_55_50" src="https://github.com/user-attachments/assets/3f1e30bc-2024-4712-98df-40becad31158" />


**4. Interactive "Health Trajectory" Model**
<img width="1024" height="960" alt="image" src="https://github.com/user-attachments/assets/643e73e0-991c-48ba-9026-2c9c971c4482" />


**5. User List Dashboard**
<img width="823" height="884" alt="image" src="https://github.com/user-attachments/assets/cbe991d0-b802-4fa8-a7f5-500afce8bea3" />
