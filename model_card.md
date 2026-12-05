# PawPal Agentic Scheduler — Model Card

## Limitations and Biases
- PawPal+ sorts tasks by time and flags overlaps, but it does not automatically build a conflict-free plan or decide which task is more important.
- Owner-availability fields exist in the schedule model, but the current scheduler does not use them to arrange tasks.
- It does not give veterinary advice or tell users what care a pet needs.
- The Streamlit form does not show a friendly message for an invalid time, and marking a task complete is in the task model rather than a button in the app.
- Cross-midnight schedules and long-term use are not fully tested, and there is no permanent save/load feature yet.

## Potential Misuse and Prevention
- Potential Misue: Assuming no warning means a safe schedule. 
    Prevention: PawPal+ only checks the times and durations entered, so it cannot catch missing or inaccurate info.
- Potential Misuse: Treating tasks as vet advice. 
    Prevention: Treat the app as a schedule organizer, and have users check with a veterinarian for health concerns.
- Potential Misuse: How to prevent misuse.
    Prevention: Keep limits clear, improve input error messages, test more edge cases, and keep the owner in charge of reviewing and fixing conflicts.

## Reliability Testing Surprises
- A task ending right when another starts counts as back-to-back instead of a conflict.
- Tasks without a start time go after timed tasks and are not checked for overlaps.
- Filtering is already in the code, but the current 11 tests do not test it yet.
- Conflict checks look across tasks for the same pet and different pets, reporting overlaps without changing or resolving them.

## AI Collaboration and Decisions
- I used AI for UML/design ideas, code suggestions, and explanations, then checked suggestions against project requirements and tested the code myself.
- Added a pet reference on tasks so the app knows which pet each task belongs to, plus task frequencies for one-time and recurring care.
- Turned down an overcomplicated suggested method because it added extra complexity that did not fit the project, and chose to check full duration ranges instead of only matching start times so overlap detection catches more real conflicts.
