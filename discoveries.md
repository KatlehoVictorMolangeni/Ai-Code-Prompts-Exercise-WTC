
## Part 1: Understanding Project Structure

### Initial Understanding

* The Task Manager app is a Java-based CLI application.
* It allows users to add, update, and manage tasks.
* Folder structure suggests a layered architecture: CLI, business logic (app), model entities, and storage.

### Technologies & Frameworks Identified

* Java 17+
* Gradle build system
* Apache Commons CLI for command parsing
* Gson for JSON serialization
* JUnit and Mockito for testing

### Directory Breakdown

* `cli/` → Command-line parsing and user interaction.
* `app/` → Core business logic (`TaskManager.java`).
* `model/` → Domain entities (`Task.java`, `TaskPriority.java`).
* `storage/` → Handles persistence (`JsonTaskStorage.java`, `TaskStorage.java`).
* `util/` → Utilities (if any).
* `test/` → Unit tests.

### Entry Points

* Main entry point: `TaskManagerCli.main()`
* TaskManager class contains business methods: `addTask()`, `updateTaskPriority()`.

### Misconceptions Corrected

* `TaskManager.java` is not the main entry; CLI is.
* Storage persists to JSON, not just temporary memory.

### Key Components & Responsibilities

| Component                     | Responsibility                |
| ----------------------------- | ----------------------------- |
| TaskManagerCli                | Handles CLI commands          |
| TaskManager                   | Core business logic           |
| Task                          | Task entity                   |
| TaskPriority                  | Enum defining priority levels |
| TaskStorage / JsonTaskStorage | Data persistence              |
| Tests                         | Verify functionality          |

### Exploration Exercise

* List all classes in `model/` and explain their purpose in one sentence.
* Trace the flow of `addTask()` from CLI input to storage.
