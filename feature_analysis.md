
## Part 2: Finding Feature Implementation (Add CSV Export)

### Initial Search

* Keywords searched: `export`, `file`, `write`, `save`, `CSV`, `tasks`
* Relevant directories checked: `storage/`, `util/`, `cli/`
* Hypothesis: CSV export likely needs access to all tasks from storage and a new utility to write CSV files.

### Feature Location

* Relevant files: `JsonTaskStorage.java` (data source), `TaskManager.java` (business logic), `TaskManagerCli.java` (user command entry), potential `util/CSVWriter.java` (new file for formatting).

### AI Insights

* Export feature affects multiple layers: CLI, business logic, storage, utility.
* Suggests adding a `getAllTasks()` method in `TaskStorage`.
* CSV formatting and writing can live in a utility class.

### Step-by-Step Plan

1. Add `List<Task> getAllTasks()` in `TaskStorage`.
2. Implement it in `JsonTaskStorage`.
3. Create `CSVWriter` utility for exporting tasks.
4. Add `exportTasks(String filename)` method in `TaskManager`.
5. Add CLI option: `--export <filename>` to trigger export.

### Questions While Exploring

* Does the storage layer already provide all tasks? If not, implement.
* Should export include all fields or only active tasks?
* Where should exceptions be handled — CLI or TaskManager?
