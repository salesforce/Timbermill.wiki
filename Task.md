
Unlike other logging systems, which uses text events to log what occurred in a system, Timbermill uses Tasks. Tasks are the basic entities in Timbermill.

### Task structure 
Every task has a number of fields representing info about what happened on the application it logged.
* _name_ - Task's name given by the user at creation.
* __id_ - A unique ID for the task.
* _env_ - On which environment this task was created.
* _status_ - Current Task status.
* _parentId_ - ID of the parent task.
* _primaryId_ - ID of the primary task, the root.
* _parentPath_ - Lists of names of the task's ancestors. Starting from the primary task, to the parent task.
* _meta.taskBegin_ - Task start time.   
* _meta.taskEnd_ - Task end time.
* _meta.duration_ - Task duration.
* _ctx.\*/string.\*/text.\*/metric.\*_ - Custom info provided by the user.

### Statuses
A task can have the following statuses: 
* `UNTERMINATED` - Task was started but not ended yet.
* `SUCCESS` - Task was closed successfully.
* `ERROR` - Task was closed with an error.
* `PARTIAL_SUCCESS` - Task was closed successfully, but was not opened. Usually points to a problem in usage.
* `PARTIAL_ERROR` - Task was closed with an error, but was not opened. Usually points to a problem in usage.
* `PARTIAL_INFO_ONLY` - Info was sent to a task, but it was not opened nor closed. Usually points to a problem in usage. 
* `CORRUPTED` - Task is corrupted. Reasons can be it was opened twice for the same ID, closed twice for the same ID or mismatch of values across its events. Corruption reason is stated under `string.corruptedReason`