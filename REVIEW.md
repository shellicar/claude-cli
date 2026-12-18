# Code review

- Report each finding on three dimensions, each judged on its own:
  - impact: how much harm it does when it happens;
  - fix risk: how likely fixing it is to cause another problem;
  - manifestation: whether it happens, and if it does, whether it clears on its own or sticks.

  Each answers a different question, and one rating hides which one matters.
- Leave the decision on what to fix to whoever reads the report: give each finding its dimensions and no rating, severity or "blocks merge".
  The reviewer sees only this change, and its job is to find problems; whether one is worth fixing depends on what it can't see, like the project's plans and what another round costs.
- Judge fix risk by the problem your suggested fix would create, on impact and manifestation like the bug itself, counting anything that works now and anything the design keeps that the fix would break; when the fix's problem outweighs the bug's, say the fix is worse than the bug.
  A suggested fix gets built, and a fix worse than the bug leaves the change worse than the review found it.
- Child processes run detached, like Exec: nothing a child prints reaches the terminal.
