# Code review

- Report each finding on three dimensions, each judged on its own:
  - impact: how much harm it does when it happens;
  - fix risk: how likely fixing it is to cause another problem;
  - manifestation: whether it happens, and if it does, whether it clears on its own or sticks.

  Each answers a different question, and one rating hides which one matters.
- Leave the decision on what to fix to whoever reads the report: give each finding its dimensions and no rating, severity or "blocks merge".
  The reviewer sees only this change, and its job is to find problems; whether one is worth fixing depends on what it can't see, like the project's plans and what another round costs.
- Child processes run detached, like Exec: nothing a child prints reaches the terminal.
