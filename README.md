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

### Example Inputs and Outputs (3 Cases)

**Case 1 — Schedule a task**

```text
Input:  Owner="Amelia", Pet="Toffee", Task="Walk Toffee", Time="07:30", Duration=30, Frequency="daily"
Output: "Walk Toffee was scheduled for Toffee."
        Schedule time: 07:30
        No scheduling conflicts detected.
```

**Case 2 — Overlapping task across pets**

Add Chuy and schedule the second task after Case 1:

```text
Input:  Owner="Amelia", Pet="Chuy", Task="Walk Chuy", Time="07:30", Duration=30, Frequency="daily"
Output: Scheduling conflicts found:
        - Warning: Walk Toffee for Toffee and Walk Chuy for Chuy overlap.
```

**Case 3 — Complete a recurring task**

This behavior is available through the Python model method, not a button in the Streamlit app. The task must be assigned to a pet and have a recurring frequency:

```text
Input:  Mark a daily task complete with Task.mark_complete()
Output: The current task is marked complete. A new incomplete occurrence is added
        to the pet's tasks, due one day after the previous due date.
```

For weekly and biweekly tasks, the next due date is 7 or 14 days later. A one-time task is marked complete without creating another occurrence.

Task validation rejects invalid time formats, priorities, and frequencies. The Streamlit form offers valid priority and frequency choices, but it does not catch an invalid time format and show a friendly message.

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

## Reproducible Execution Evidence

Run these commands from the repository root. Machine-specific absolute paths are omitted from the test transcript.

### `python main.py`

```text
==========================================
           TODAY'S SCHEDULE
==========================================
Owner: Amelia

7:30 AM
------------------------------------------
  Task:      Walk Toffee
  Pet:       Toffee
  Duration:  30 minutes
  Priority:  High
  Frequency: Daily

  Task:      Walk Chuy
  Pet:       Chuy
  Duration:  30 minutes
  Priority:  High
  Frequency: Daily


6:00 PM
------------------------------------------
  Task:      Bathe Toffee
  Pet:       Toffee
  Duration:  30 minutes
  Priority:  Medium
  Frequency: Every two weeks


6:30 PM
------------------------------------------
  Task:      Bathe Chuy
  Pet:       Chuy
  Duration:  30 minutes
  Priority:  Medium
  Frequency: Every two weeks


7:15 PM
------------------------------------------
  Task:      Cut Toffee's nails
  Pet:       Toffee
  Duration:  15 minutes
  Priority:  Low
  Frequency: Every two weeks


7:30 PM
------------------------------------------
  Task:      Cut Chuy's nails
  Pet:       Chuy
  Duration:  15 minutes
  Priority:  Low
  Frequency: Every two weeks

==========================================
INCOMPLETE TASKS FOR TOFFEE
==========================================
- 7:30 AM - Walk Toffee
- 7:15 PM - Cut Toffee's nails
==========================================
CONFLICT REMINDERS
==========================================
- Warning: Walk Toffee for Toffee and Walk Chuy for Chuy overlap.
```

### `python -m pytest -v`

```text
============================= test session starts =============================
platform win32 -- Python 3.13.15, pytest-9.1.1, pluggy-1.6.0
rootdir: .
plugins: anyio-4.11.0
collected 11 items

tests/tests/test_pawpal.py::test_task_completion_changes_status PASSED   [  9%]
tests/tests/test_pawpal.py::test_adding_task_increases_pet_task_count PASSED [ 18%]
tests/tests/test_pawpal.py::test_completing_recurring_task_adds_next_occurrence PASSED [ 27%]
tests/tests/test_pawpal.py::test_recurring_task_intervals_match_frequency PASSED [ 36%]
tests/tests/test_pawpal.py::test_completing_once_task_does_not_add_another_task PASSED [ 45%]
tests/tests/test_pawpal.py::test_conflict_warnings_identify_same_pet_overlaps PASSED [ 54%]
tests/tests/test_pawpal.py::test_conflict_warnings_identify_different_pet_overlaps PASSED [ 63%]
tests/tests/test_pawpal.py::test_back_to_back_tasks_do_not_create_conflict_warning PASSED [ 72%]
tests/tests/test_pawpal.py::test_tasks_are_sorted_in_chronological_order PASSED [ 81%]
tests/tests/test_pawpal.py::test_completing_daily_task_creates_task_for_following_day PASSED [ 90%]
tests/tests/test_pawpal.py::test_scheduler_flags_tasks_with_duplicate_start_times PASSED [100%]

============================= 11 passed in 0.17s ==============================
```

## Reflection

Building this showed me that AI helps most when I break the work into smaller problems, check the code myself, and test what actually happens. I still need to decide which suggestions fit the project and keep the design simple. My project reflection is in `reflection.md`.


## Portfolio Summary

- **GitHub Repository:** [PawPal Agentic Scheduler](https://github.com/AMCoderN109/applied-ai-system-project)
- **What This Says About Me as an AI Engineer:** I use AI as a helpful coding parther to speed up designed, help me with complex codes, and help me figure out weird bugs that occuring when building a program. What this say about me is I'm opened minded when using  AI as an engineering but I still use reason and human judgement when I feel that something feels off or could be better in coding. I'm also know when I'm struggling and I need assisstance and AI is the best tool to help me with that. 
