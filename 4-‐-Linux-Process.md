A **Process** is an instance of a running program. It has its own memory space, system resources, and execution state.

**PID (Process ID)**: Each process in Linux is assigned a unique identifier called PID. This helps the system manage and track processes.

**PPID (Parent Process ID)**: This is the PID of the process that started (or is the parent of) the current process.

## Process Type:

### Interactive Processes:

* Definition: Processes that require user interaction to perform their tasks.

* Characteristics: They typically handle user inputs directly and provide interactive feedback.

* Examples: Command-line interfaces, GUI applications like text editors.

### Batch Processes

* Definition: Processes that run without user interaction and usually execute a batch of tasks.

* Characteristics: They are often scheduled to run during off-peak hours or automated tasks.

* Examples: Data processing scripts, batch job schedulers like cron jobs.

### Real-time Processes

* Definition: Processes that require immediate and deterministic responses to external events.

* Characteristics: They operate with strict timing constraints and high priority to ensure timely execution.

* Examples: Control systems in industrial applications, real-time data processing tasks.

### Daemon Processes

* Definition: Background processes that start at boot time and run continuously or at scheduled intervals.

* Characteristics: They do not interact directly with users and often provide system services.

Examples:

`cron`: Manages scheduled tasks.

`sshd`: Handles incoming SSH connections.


## Process States:

* **Running (R)**: The process is currently being executed.

* **Waiting (S)**: The process is waiting for some event or condition (e.g., I/O operations).

* **Stopped (T)**: The process has been stopped, usually by receiving a signal.

* **Zombie (Z)**: The process has completed execution but still has an entry in the process table. This happens when the parent process hasn't yet read the exit status.

* **Dead**: A process that has terminated and is no longer in the process table.

## Process Management Commands:

`ps`: Displays information about running processes.

Example: ps aux shows detailed information about all processes.

`top`: Provides a dynamic, real-time view of system processes, including CPU and memory usage.

Example: top displays a list of processes with their resource usage.

`htop`: An interactive process viewer that is a more user-friendly alternative to top.

Example: htop provides a colorful, interactive display of processes.

`pstree`: Shows processes in a tree format, indicating parent-child relationships.

Example: pstree displays a hierarchical view of processes.

`kill`: Sends signals to processes, commonly used to terminate processes.

Example: kill -9 PID forcefully kills the process with the specified PID.

`pkill`: Kills processes based on name or other attributes.

Example: pkill process_name terminates all processes matching the name.

## Process Control

**Signals**: Processes can receive signals to perform various actions (e.g., termination, pause). Signals can be sent using commands like kill and are used for process control and communication.

### Common signals:
**SIGTERM (15)**: Request for termination (graceful shutdown).

**SIGKILL (9)**: Forceful termination (immediate and cannot be caught or ignored).

**SIGSTOP (19)**: Pauses the process (can be resumed with SIGCONT).


