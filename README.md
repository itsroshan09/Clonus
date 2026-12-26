# Clonus · Digital health twin

A Django prototype for exploring how changes to a fictional profile affect a rule-based score. The dashboard pairs the score with reasons and lifestyle suggestions so users can trace a change back to the input.

## How it works

| Source | Responsibility |
| --- | --- |
| [twin_app/urls.py](twin_app/urls.py) | Maps registration, dashboard and profile update routes. |
| [twin_app/models.py](twin_app/models.py) | Stores profile fields in `PatientProfile`. |
| [twin_app/views.py](twin_app/views.py) | Handles registration and updates, then prepares dashboard responses. |
| [twin_app/health_logic.py](twin_app/health_logic.py) | Starts at 100, applies rule-based deductions and returns reasons and tips. |

## Local setup

Use a fresh virtual environment with Python 3.10. In a disposable working copy, point the SQLite database in `clonus_project/settings.py` at a new local file so the demo starts without existing records.

```sh
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py runserver
```

Open [localhost:8000](http://127.0.0.1:8000/) and use synthetic records. The dependency versions are listed in [requirements.txt](requirements.txt).

## Walkthrough

Open `/register/` and enter a fictional profile. Find it under `/dashboard/`, record the score and edit one value at a time. Compare the explanation with the relevant condition in `calculate_health_score`.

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
