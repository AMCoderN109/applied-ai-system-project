# PawPal Agentic Scheduler

This project upgrades PawPal into a schedule planner with an agentic workflow that checks tasks, spots time overlaps, and shows clear results. It helps pet owners keep up with pet care without missing tasks or overlooking time clashes.

## Original Project

This project comes from **PawPal (`ai110-module2show-pawpal-starter`)** in Modules 1–3. Originally, it let owners add pets and tasks, sort schedules by time, filter tasks by pet and completion status, create next due dates for recurring tasks, and show warnings when task times overlapped.

## Architecture Overview

Check `diagrams/architecture.mmd` for the flow diagram and `diagrams/models.mmd` for the class diagram (`Owner`, `Pet`, `Task`, `Schedule`). Input goes through basic checks, moves into the agentic workflow and scheduling logic, and outputs the schedule, warnings, and logs, with human review and tests checking how it behaves.


## Setup

Clone the repository and set up your environment:

```bash
git clone https://github.com/AMCoderN109/applied-ai-system-project.git
cd applied-ai-system-project
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Launch the Streamlit app:
streamlit run app.py
# Or run the terminal demo:
python main.py
```

## 📐 Smarter Scheduling


| Feature | Method(s) | Notes |
|---------|-----------|-------|
| Task sorting | `Schedule.sort_by_time()` | Sorts all owner tasks by their start time in `HH:MM` format. Tasks without a time go at the end. |
| Filtering | `Schedule.filter_tasks()` | Shows tasks for one pet and checks whether they are completed or incomplete. |
| Conflict handling | `Schedule.detect_conflicts()` and `Schedule.conflict_warnings()` | Checks whether task times overlap based on each task's start time and duration. It checks tasks for the same pet and different pets, then returns a warning instead of stopping the program. |
| Recurring tasks | `Task.mark_complete()` and `Task._recurrence_days()` | When a daily, weekly, or biweekly task is completed, it creates a new task for the next due date. |

## Sample Interactions

1. **Add a pet and task:** Add Toffee, then schedule a 30-minute walk for 07:30 (7:30 AM). The task appears in the schedule in time order.
2. **Check for an overlap:** Schedule a 30-minute walk for Chuy at 07:30 too. PawPal+ flags that the two walks overlap.
3. **Complete a recurring task:** When you mark a recurring task complete with `Task.mark_complete()`, PawPal+ marks it done and creates the next occurrence with its next due date. A one-time task is marked complete without creating another occurrence.
4. **Try invalid input:** Task validation rejects invalid time formats, priorities, and frequencies. The Streamlit form offers valid priority and frequency choices, but it does not catch an invalid time format and show a friendly message.

To see the sample schedule and its conflict warning in the terminal, run:

```bash
python main.py
```

## Design Decisions

- **Keep responsibilities clear:** Owners hold pets, pets hold their tasks, and each task points back to its pet. The schedule handles sorting, filtering, and finding overlaps.
- **Check actual time ranges:** Conflict detection uses both start time and duration, and checks tasks for the same pet as well as different pets. Tasks scheduled back-to-back are not treated as conflicts.
- **Trade-off:** PawPal+ warns about overlaps rather than choosing which task to move. This keeps the owner in control, though they need to resolve the conflict themselves.

## Testing Summary

- **What worked:** All 11 tests passed. They cover task completion, recurring due dates, chronological sorting, and overlap checks, including duplicate start times and back-to-back tasks.
- **What didn't:** No failing tests came up. Invalid input in the Streamlit form is not handled with a friendly message yet.
- **What I would test next:** Try more invalid form inputs, tasks without a start time, and schedules that cross into another day.

Run the tests from the project root with:

```bash
python -m pytest
```

## Reliability & Evaluation

### Proof It Works
- Ran `python -m pytest`; all 11 tests passed for task completion, chronological sorting, recurring due dates, and overlap checks, including duplicate start times and back-to-back tasks. Filtering works in the app but is not covered by these tests.
- Ran `python main.py` and confirmed its sample schedule and overlap warning match the README's description.
- Checked README feature claims against the code and ran `git diff --check`; no formatting issues were reported.

### Weaknesses & Limits
- Automated tests do not cover every Streamlit interaction or edge case.
- Invalid time input in the Streamlit form still does not show a friendly message.

### Summary
All 11 existing tests passed, supporting the behaviors they cover. Filtering is not yet covered by automated tests, and invalid time input in the Streamlit form still needs friendlier handling.

## Reflection

Building this showed me that AI helps most when I break the work into smaller problems, check the code myself, and test what actually happens. I still need to decide which suggestions fit the project and keep the design simple. My project reflection is in `reflection.md`.
