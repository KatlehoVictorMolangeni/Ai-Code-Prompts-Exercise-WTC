## Task Manager Codebase Exercise Summary

### Initial vs Final Understanding

* **Initial Understanding**: Task Manager is a Java CLI app with layered structure (CLI, app, model, storage). Expected features: add, update tasks; unclear storage details.
* **Final Understanding**: Confirmed CLI entry point, JSON persistence, patch object pattern for updates, layered architecture. Storage and utility responsibilities clarified.

### Insights Gained From AI Prompts

* **Prompt 1**: Confirmed project structure, clarified entry points, mapped components and responsibilities.
* **Prompt 2**: Guided me to locate feature implementation paths, taught how to trace commands through CLI → app → storage → utility.
* **Prompt 3**: Deepened domain understanding, clarified entity relationships, showed business logic patterns, explained patch objects, highlighted domain questions.

### Approach to Implementing New Business Rule

> Rule: Tasks overdue >7 days → mark as ABANDONED unless HIGH priority.

1. Add `dueDate` and `ABANDONED` status.
2. Implement `autoAbandonOverdueTasks()` in `TaskManager`.
3. Iterate tasks, check conditions, update status.
4. Persist updates through `TaskStorage`.
5. Optionally add CLI trigger: `--cleanup`.

### Reflection and Future Strategy

* AI prompts accelerated understanding of unfamiliar code.
* Still uncertain about full task lifecycle and timing of rules.
* Next steps: run unit tests, explore app behavior manually, create sequence diagrams.
* Learned strategy: Use AI prompts systematically for project structure, feature location, and domain comprehension.

### Repository Content Summary

* `discoveries.md` → Part 1 exploration log.
* `feature_analysis.md` → Part 2 CSV export feature mapping.
* `domain_model.md` → Part 3 domain analysis and diagram.
* `final_summary.md` → Consolidated submission and reflection.

This submission demonstrates structured exploration, AI-assisted understanding, and planning for new feature implementation as a junior developer joining an unfamiliar codebase.
