## Part 3: Understanding Domain Model

### Domain Entities

* **Task**: Represents a single task, contains id, title, priority, and status.
* **TaskPriority**: Enum representing LOW, MEDIUM, HIGH priorities.
* **TaskStatus**: Enum for task states (TODO, DONE, ABANDONED, etc.).
* **TaskManager**: Core business logic, adds/updates tasks, manages rules.
* **TaskStorage / JsonTaskStorage**: Stores tasks in JSON file, provides add/update methods.

### Code Snippet Analysis

```java
newPriority = TaskPriority.fromValue(newPriorityValue);
updates.setPriority(newPriority);
return getStorage().updateTask(taskId, updates);
```

* `TaskPriority.fromValue()` validates numeric input to enum.
* Temporary `Task` object (`updates`) used as a patch for updating.
* Update logic interacts with storage to persist changes.

### Insights

* Tasks have unique IDs and priorities that drive business logic.
* Storage layer abstracts persistence.
* Patch object pattern used for updates.

### Domain Questions (AI Prompt)

1. Why might high-priority tasks behave differently in automation rules?
2. How should invalid priority updates be handled?
3. What happens if task ID does not exist?
4. How do priority and status interact?
5. Should abandoned tasks be exposed to the user?

### Entity Diagram (Conceptual)

```
Task
 ├── id : String
 ├── title : String
 ├── priority : TaskPriority
 └── status : TaskStatus

TaskManager
 ├── addTask()
 ├── updateTaskPriority()
 └── exportTasks()

TaskStorage
 ├── addTask()
 ├── updateTask()
 └── getAllTasks()

JsonTaskStorage
 └── Map<String, Task> tasks
```
