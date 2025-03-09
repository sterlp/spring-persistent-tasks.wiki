# Cancel a queued trigger

In general any trigger/task which is not running can be canceled. As soon it is in the running state it cannot be canceled anymore.

# Cancel running task

As soon a task is triggered, a task may decide to cancel or to fail itself. Both will suppress any outstanding retries of the retry strategy.

<img width="943" alt="Cancel a running Task" src="https://github.com/user-attachments/assets/91f2fc8b-a1ad-4284-b6ab-f31e9a5379f0" />
