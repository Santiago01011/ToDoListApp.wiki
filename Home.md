Welcome to the ToDoListApp wiki!
# Documentation for Task Management System

## Overview
This documentation provides an overview of the key components of the Task Management System, including the `Task`, `TaskHandler`, and `TaskJsonBuilder` classes. These classes are responsible for managing tasks, handling JSON serialization/deserialization, and providing utility methods for task operations.

---

## `Task.java`
The `Task` class represents a task in the To-Do List application. It includes attributes, a builder pattern for object creation, and utility methods.

### Attributes
- **`task_id`**: Unique identifier for the task.
- **`task_title`**
- **`description`**
- **`status`**: Current status of the task (e.g., "pending", "completed", "in_progress").
- **`sync_status`**: Sync status of the task (e.g., "new", "update", "sync").
- **`due_date`**
- **`created_at`**: Time when the task was created.
- **`updated_at`**: Time when the task was last updated.
- **`deleted_at`**: Time when the task was deleted.
- **`last_sync`**: Time of the last sync operation.
- **`folder_id`**: Identifier for the folder associated to the task.
- **`folder_name`**

### Builder Pattern

The `Task` class implements a Builder pattern that allows for flexible and dynamic task creation. It provides a clear and readable way to construct objects without needing multiple constructors or static factory methods.

#### Example:
```java
Task task = new Task.Builder("Task Title")
    .description("Task Description")
    .status("pending")
    .dueDate(LocalDateTime.now())
    .build();
```

### Utility Method
- **`viewTaskDesc()`**: Returns a string representation of the task's details.

---

## `TaskHandler.java`
The `TaskHandler` class manages the list of tasks and provides methods for adding, loading, and preparing tasks for synchronization.

### Attributes
- **`userTasksList`**: A list of `Task` objects representing the user's tasks in memory.

### Methods
- **`addTask(String title, String description, String status, String targetDate, String folderName, String sync_status)`**:
  Adds a new task to the `userTasksList` using the `Task.Builder`.

- **`prepareSyncJson(String sync_status)`**:
  Filters tasks by their `sync_status` and creates a JSON file for synchronization.

- **`prepareLocalTasksJson()`**:
  Saves all tasks in `userTasksList` to a local JSON file, to enable a offline mode in the next iteration.

- **`loadTasksFromJson()`**:
  Loads tasks from a JSON file. Ensures the file exists and resets it if the structure is invalid.

### Helper Methods
- **`isInvalidJsonStructure(File file, ObjectMapper mapper)`**: Checks if the JSON file has a valid structure.
- **`ensureJsonFileExists(File file, ObjectMapper mapper)`**: Ensures the JSON file exists and creates it if necessary.
- **`resetJsonFile(File file, ObjectMapper mapper)`**: Resets the JSON file to an empty structure.
- **`parseTasksFromJson(File file, ObjectMapper mapper)`**: Parses tasks from the JSON file.
- **`createTaskFromMap(Map<String, Object> taskMap)`**: Creates a `Task` object from a map of attributes.

---

## `TaskJsonBuilder.java`
The `TaskJsonBuilder` class handles the creation and management of JSON files for tasks.

### Attributes
- **`BASE_DIRECTORY`**: The base directory for storing JSON files.

### Methods
- **`buildJsonFile(Stream<Task> taskStream, String fileName)`**:
  Creates a JSON file from a stream of tasks. Each task is serialized into a map of attributes.

- **`createEmptyJsonFile(String filePath)`**:
  Creates an empty JSON file with a "tasks" wrapper.

### Usage
Used by `TaskHandler` to save tasks locally or prepare them for synchronization.


# To-Do List Desktop Application: Optimized Sync Process

## Overview
This document outlines the optimized synchronization process between the local application and cloud database for the To-Do List desktop application. The process is designed to minimize resource usage while ensuring data consistency across platforms.

## Sync Process Flow

### 1. Initial Assessment
```
START
└── Check local task list
    ├── If EMPTY → First-time sync
    └── If NOT EMPTY → Differential sync
```

### 2. First-Time Sync
```
FIRST_TIME_SYNC
├── Retrieve all tasks from cloud database
├── Store locally with "cloud" sync status
├── Set last sync timestamp in the tasks.json file
└── END
```

### 3. Differential Sync Process
```
DIFFERENTIAL_SYNC
├── Classify Local Tasks
│   ├── Identify "new" tasks (to be uploaded)
│   ├── Identify "updated" tasks (to be updated in cloud)
│   └── Identify "deleted" tasks (to be soft-removed from cloud)
│
├── If local changes exist
│   └── Prepare JSON string for each: new, updated, deleted tasks
│
├── If no local changes
│   └── Request only cloud tasks modified since last sync, stored in tasks.json
│
├── Conflict Resolution
│   └── For each task that exists both locally and in cloud:
│       ├── If local task marked "updated" → Prefer local version
│       ├── If cloud task has newer timestamp → Prefer cloud version
│       └── Otherwise → Prefer local version
│
├── Apply Changes
│   ├── Upload new/updated/deleted tasks to cloud
│   ├── Update local task list with reconciled data
│   └── Mark all synced tasks with "cloud" status
│
├── Update last sync timestamp
└── END
```

## Task Synchronization States

| State     | Description                                          | Action Required                       |
|-----------|------------------------------------------------------|---------------------------------------|
| `new`     | Task exists locally but not in cloud                 | Insert to cloud                       |
| `updated` | Task exists in both places but local has changes     | Update in cloud                       |
| `deleted` | Task marked for deletion locally                     | Soft remove from cloud                |
| `cloud`   | Task is synchronized with cloud                      | No action needed                      |
| `local`   | Task has just been modified locally                  | Sync to `cloud`                       |

## Optimization Techniques

### Database Interactions
1. **Incremental Data Retrieval**
   - Only retrieve tasks modified since last sync
   - Use timestamp filtering in database queries

2. **Batch Operations**
   - Group operations by type (insert/update/delete)
   - Use bulk operations instead of individual calls

### Network Resource Conservation
1. **Minimal Payload**
   - Only transmit changed properties of tasks
   - Use differential sync techniques

2. **Optimized JSON Structure**
   - Single JSON payload for each operation type
   - Structured for efficient parsing and processing

### Local Processing Efficiency
1. **In-Place Updates**
   - Modify existing task objects when possible
   - Avoid unnecessary object creation

2. **Indexed Lookups**
   - Use Map structures for O(1) task lookups by ID
   - Minimize list iterations

## Error Handling & Recovery

### Failure Scenarios
1. **Network Interruptions**
   - Save sync state before transmission
   - Resume from last consistent state

2. **Conflict Resolution Failures**
   - Log unresolvable conflicts
   - Provide manual resolution options

3. **Database Errors**
   - Implement retry mechanisms
   - Fall back to local-only mode when persistent

## Implementation Notes

1. **Task Metadata**
   - Each task must track:
     - `sync_status` (string)
     - `last_sync` (timestamp)
     - `task_id` (UUID - temporary for new local tasks)

2. **Storage Requirements**
   - Local storage: JSON file per user
   - Cloud storage: PostgreSQL with JSONB support

3. **Additional Database Functions**
   - `retrieve_tasks_modified_since_in_jsonb(user_uuid, timestamp)`
   - Enhanced versions of existing insert/update functions

4. **User Experience**
   - Background sync operations when possible
   - Visual indicators for sync status
   - Conflict resolution prompts when needed

```