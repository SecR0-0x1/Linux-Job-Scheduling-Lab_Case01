# Linux Job Scheduling & Lifecycle Management
## Hands-on Lab — Detailed Requirements and Solution

**Environment:** Ubuntu Linux  
**Topics:** Linux services, `systemd`, one-time scheduling with `at`, recurring scheduling with `cron`, redirection, and command environments.

> **Note:** Job IDs, timestamps, process IDs, and service uptime are examples from the lab environment. Your values may differ.

---

# Part 1 — Requirements and Concepts

## 1. Linux Service Management

### Requirements

- **Service:** A background program that provides a system function.
- **systemd:** A system and service manager used to start and manage Linux services.
- `start`: Starts a stopped service.
- `stop`: Stops a running service.
- `restart`: Stops and starts a service again.
- `status`: Displays the current service state and recent information.
- `enable`: Configures a service to start automatically at boot.
- `disable`: Prevents automatic startup at boot.
- `is-active`: Checks whether a service is currently active.
- `is-enabled`: Checks whether a service is enabled at boot.

### Commands

```bash
systemctl status SERVICE
systemctl start SERVICE
systemctl stop SERVICE
systemctl restart SERVICE
systemctl enable SERVICE
systemctl disable SERVICE
systemctl is-active SERVICE
systemctl is-enabled SERVICE
```

**Important:** `start` affects the service now; `enable` affects automatic startup at boot.

## 2. One-Time Task Scheduling (`at`)

### Requirements

Understand how to schedule a command to run **once** in the future.

- **at:** Submits a one-time job.
- **atd:** Background daemon that executes jobs submitted with `at`.
- **atq:** Lists pending jobs and their IDs.
- **atrm:** Removes a pending job.
- **at -c JOB_ID:** Displays the commands stored in a queued job.

### Commands

```bash
at
atq
atrm JOB_ID
at -c JOB_ID
```

Non-interactive submission:

```bash
echo "command" | at now + 2 minutes
```

## 3. Recurring Task Scheduling (`cron`)

### Requirements

- **cron:** Background scheduler that runs recurring jobs.
- **crontab:** The current user's table of cron schedules.
- **crontab -e:** Edits the current user's crontab.
- **crontab -l:** Lists the current user's scheduled jobs.
- **crontab -r:** Removes the current user's entire crontab.

### Cron schedule format

```text
minute hour day-of-month month day-of-week command
```

Examples:

```text
* * * * * command       # Every minute
0 2 * * * command       # Every day at 02:00 AM
0 9 * * 1 command       # Every Monday at 09:00 AM
```

| Field | Allowed values |
|---|---|
| Minute | 0–59 |
| Hour | 0–23 |
| Day of month | 1–31 |
| Month | 1–12 |
| Day of week | 0–7 (Sunday is 0 or 7) |

`*` means every valid value for that field.

## 4. Standard Input / Output Redirection

### Requirements

| Operator | Function |
|---|---|
| `>` | Redirects standard output to a file, replacing its contents |
| `>>` | Appends standard output to a file |
| `|` | Sends one command's output to another command's input |
| `2>` | Redirects standard error to a file |
| `&>` | Redirects standard output and standard error in Bash |

Examples:

```bash
date > /tmp/test.txt
date >> /tmp/test.txt
command 2> /tmp/errors.txt
command &> /tmp/output-and-errors.txt
```

**Important:** `>` replaces existing contents; `>>` preserves them and appends new output.

## 5. Process Environment Restrictions

### Requirements

Commands executed by `at` and `cron` may run with a different environment from the interactive terminal.

- **PATH:** Directories searched for executable commands.
- **HOME:** The user's home directory.
- **SHELL:** The shell used to interpret commands.
- **Working directory:** The directory from which a command runs.

A command may work in a terminal but fail in a scheduled job because the scheduled process may have a different environment. Prefer absolute paths:

```bash
/usr/bin/date
/usr/bin/uname
```

Find command paths with:

```bash
which date
which uname
```

---

# Part 2 — Hands-on Lab Solution

## Task 1: Inspect atd Daemon State

### Requirement

Verify that the one-time job execution utility is installed and its daemon is active.

### Step 1: Check whether `at` is installed

```bash
at -V
```

**Output (example):**

```text
at version 3.2.5
Please report bugs to the Debian bug tracking system (http://bugs.debian.org/)
or contact the maintainers (at@packages.debian.org)
```

**Explanation:** The version output confirms that the `at` utility is installed.

### Step 2: Inspect the `atd` service

```bash
systemctl status atd
```

**Output (example):**

```text
● atd.service - Deferred execution scheduler
     Loaded: loaded (/usr/lib/systemd/system/atd.service; enabled; preset: enabled)
     Active: active (running)
       Docs: man:atd(8)
   Main PID: 845 (atd)
      Tasks: 1
     Memory: 132.0K
      CGroup: /system.slice/atd.service
             └─845 /usr/sbin/atd -f
```

**Explanation:**
- `Loaded: loaded` means the service unit is available.
- `enabled` means it is configured to start automatically at boot.
- `Active: active (running)` confirms that the daemon is currently running.
- `Main PID` identifies the main process.

### Step 3: Verify that the service is active

```bash
systemctl is-active atd
```

**Output:**

```text
active
```

If the service is inactive, start it:

```bash
sudo systemctl start atd
```

To enable automatic startup at boot:

```bash
sudo systemctl enable atd
```

---

## Task 2: Schedule a One-Time Task (`at`)

### Requirement

- **Schedule:** Exactly 2 minutes from the current system time.
- **Action:** Write the current date and time to `/tmp/at-test.txt`.
- **Execution:** Submit the job non-interactively through standard input piping.

### Step 1: Submit the job

```bash
echo "date > /tmp/at-test.txt" | at now + 2 minutes
```

**Output (example):**

```text
warning: commands will be executed using /bin/sh
job 4 at Thu Dec 17 14:26:00 2026
```

**Explanation:**
- `echo` sends the command as standard input.
- `at now + 2 minutes` schedules it two minutes later.
- `date` prints the date and time when the job executes.
- `>` writes the output to `/tmp/at-test.txt`.

### Step 2: Check the pending queue

```bash
atq
```

**Output (example):**

```text
4    Thu Dec 17 14:26:00 2026 a secr0-0x1
```

The first column is the job ID. The remaining columns show its scheduled time, queue, and owner.

### Step 3: Verify the output after execution

Wait until the scheduled time has passed, then run:

```bash
cat /tmp/at-test.txt
```

**Output (example):**

```text
Thu Dec 17 02:26:00 PM EET 2026
```

**Explanation:** The file was created and contains the timestamp written by the scheduled job.

---

## Task 3: Audit and Verify One-Time Jobs

### Requirement

List pending `at` jobs, identify a job ID, inspect its stored commands, and verify the resulting output.

### Step 1: List pending jobs

```bash
atq
```

**Output (example):**

```text
5    Thu Dec 17 14:32:00 2026 a secr0-0x1
7    Thu Dec 17 14:32:00 2026 a secr0-0x1
6    Thu Dec 17 14:32:00 2026 a secr0-0x1
9    Thu Dec 17 14:32:00 2026 a secr0-0x1
8    Thu Dec 17 14:32:00 2026 a secr0-0x1
```

**Explanation:** `atq` displays jobs waiting to be executed. The job ID is in the first column.

### Step 2: Inspect a specific job

Use an ID that appears in your own `atq` output:

```bash
at -c 5
```

**Output:** The command displays the shell script and environment variables saved for that job, including the command that will be executed.

**Explanation:** `at -c JOB_ID` does not execute the job; it displays its stored contents. Here, `5` is the example job ID.

### Step 3: Wait for the scheduled execution

Wait until the job's scheduled time has passed.

### Step 4: Verify the output file

```bash
cat /tmp/at-test.txt
```

**Output (example):**

```text
Thu Dec 17 02:26:00 PM EET 2026
/home/secr0-0x1/Desktop/case_study01
Thu Dec 17 02:32:00 PM EET 2026
Linux
```

**Explanation:** The file contains output from commands scheduled during the lab. Your output depends on the commands submitted and their execution times.

---

## Task 4: Manage and Cancel Queued Jobs

### Requirement

Schedule a one-time job for 5 minutes later, identify its job ID, cancel it before execution, and verify that it has been removed.

### Step 1: Schedule a job

```bash
echo 'echo "Hello Senior Academy" >> /tmp/at-test.txt' | at now + 5 minutes
```

**Output (example):**

```text
warning: commands will be executed using /bin/sh
job 11 at Thu Dec 17 14:44:00 2026
```

**Explanation:** The outer `echo` submits a command to `at`. When executed, the scheduled command appends the message to `/tmp/at-test.txt`.

### Step 2: List pending jobs

```bash
atq
```

**Output (example):**

```text
15    Thu Dec 17 14:41:00 2026 a secr0-0x1
16    Thu Dec 17 14:41:00 2026 a secr0-0x1
14    Thu Dec 17 14:41:00 2026 a secr0-0x1
12    Thu Dec 17 14:41:00 2026 a secr0-0x1
13    Thu Dec 17 14:41:00 2026 a secr0-0x1
11    Thu Dec 17 14:44:00 2026 a secr0-0x1
```

Identify the ID of the job you just created. In this example, it is `11`.

### Step 3: Cancel the job

```bash
atrm 11
```

Replace `11` with your actual job ID.

### Step 4: Verify removal

```bash
atq
```

**Expected result:** Job `11` should no longer appear in the queue.

---

## Task 5: Inspect cron Daemon State

### Requirement

Verify that the recurring task scheduler service is active and enabled.

### Step 1: Inspect the cron service

```bash
systemctl status cron
```

**Output (example):**

```text
● cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: active (running)
       Docs: man:cron(8)
   Main PID: 826 (cron)
      Tasks: 1
     Memory: 1.1M
      CGroup: /system.slice/cron.service
             └─826 /usr/sbin/cron -f -P
```

**Explanation:** `Active: active (running)` confirms that cron is running. `enabled` indicates that it is configured to start automatically during boot.

### Step 2: Check whether cron is active

```bash
systemctl is-active cron
```

**Output:**

```text
active
```

### Step 3: Check whether cron is enabled

```bash
systemctl is-enabled cron
```

**Output:**

```text
enabled
```

---

## Task 6: Configure Minute-Interval Recurring Tasks

### Requirement

Create a recurring cron job that runs every minute and writes the current timestamp to `/tmp/cron-test.txt`.

### Step 1: Open the current user's crontab

```bash
crontab -e
```

**Output (example):**

```text
crontab: installing new crontab
```

### Step 2: Add the schedule

Add this line:

```cron
* * * * * date > /tmp/cron-test.txt
```

**Schedule explanation:**

| Field | Value | Meaning |
|---|---|---|
| Minute | `*` | Every minute |
| Hour | `*` | Every hour |
| Day of month | `*` | Every day of the month |
| Month | `*` | Every month |
| Day of week | `*` | Every day of the week |

The command replaces the file contents with the current timestamp every minute.

You can also add a second line to append the operating system name:

```cron
* * * * * uname >> /tmp/cron-test.txt
```

### Step 3: Verify the crontab

```bash
crontab -l
```

**Relevant output:**

```cron
* * * * * date > /tmp/cron-test.txt
* * * * * uname >> /tmp/cron-test.txt
```

### Step 4: Inspect the output file

```bash
cat /tmp/cron-test.txt
```

**Output (example):**

```text
Thu Dec 17 03:22:01 PM EET 2026
Linux
```

**Explanation:** `date` writes the timestamp, while `uname` appends the system name to the same file.

---

## Task 7: Audit Recurring Job Output

### Requirement

Allow 2–3 minutes to pass, inspect the output file, and confirm that the cron job continues to run every minute.

### Step 1: Wait for 2–3 minutes

Allow enough time for the scheduled job to run more than once.

### Step 2: Inspect the file

```bash
cat /tmp/cron-test.txt
```

**Output (example):**

```text
Thu Dec 17 03:27:01 PM EET 2026
```

### Step 3: Check again after another minute

```bash
cat /tmp/cron-test.txt
```

**Output (example):**

```text
Thu Dec 17 03:28:01 PM EET 2026
```

Check once more:

```bash
cat /tmp/cron-test.txt
```

**Output (example):**

```text
Thu Dec 17 03:29:01 PM EET 2026
```

**Explanation:** The timestamp changes as the cron job runs. Because the schedule uses `* * * * *`, the command is triggered every minute.

**Note:** `date >` replaces the previous timestamp every minute. Use `date >>` if you want to keep a history of every run.

---

## Task 8: Configure Off-Peak Daily Schedules

### Requirement

Create a daily maintenance job that runs at 02:00 AM and appends a status message to `/tmp/daily-task.txt`.

### Step 1: Edit the crontab

```bash
crontab -e
```

### Step 2: Add the daily schedule

```cron
0 2 * * * echo "Daily maintenance completed successfully" >> /tmp/daily-task.txt
```

**Schedule explanation:**

| Field | Value | Meaning |
|---|---|---|
| Minute | `0` | At minute zero |
| Hour | `2` | At 02:00 AM |
| Day of month | `*` | Every day |
| Month | `*` | Every month |
| Day of week | `*` | Every day of the week |

`>>` appends the message instead of replacing the existing file contents.

### Step 3: Verify the schedule

```bash
crontab -l
```

**Relevant output:**

```cron
* * * * * date > /tmp/cron-test.txt
* * * * * uname >> /tmp/cron-test.txt
0 2 * * * echo "Daily maintenance completed successfully" >> /tmp/daily-task.txt
```

**Explanation:** The daily job is saved in the current user's crontab and runs at 02:00 AM according to the system's time and timezone.

---

## Task 9: Crontab Lifecycle Management & Cleanup

### Requirement

Display the current user's cron table, open it for editing, remove the test schedules created in Tasks 6 and 8, and verify that no active test jobs remain.

### Step 1: Display the current crontab

```bash
crontab -l
```

**Relevant output before cleanup:**

```cron
* * * * * date > /tmp/cron-test.txt
* * * * * uname >> /tmp/cron-test.txt
0 2 * * * echo "Daily maintenance completed successfully" >> /tmp/daily-task.txt
```

### Step 2: Open the crontab editor

```bash
crontab -e
```

### Step 3: Remove the test entries

Delete the three test schedule lines:

```cron
* * * * * date > /tmp/cron-test.txt
* * * * * uname >> /tmp/cron-test.txt
0 2 * * * echo "Daily maintenance completed successfully" >> /tmp/daily-task.txt
```

Save the file and exit the editor.

**Explanation:** Removing these lines prevents the test jobs from continuing to run and repeatedly modifying the test files.

**Alternative:** `crontab -r` removes the current user's entire crontab. Use it only if you intend to delete every scheduled job for that user, not just the lab entries.

### Step 4: Verify the cleanup

```bash
crontab -l
```

**Expected result:** No active test schedule lines should remain. Depending on the system, the command may report that no crontab exists or display an empty crontab.

---

# Part 3 — Important Notes and Best Practices

## `at` vs `cron`

| Feature | `at` | `cron` |
|---|---|---|
| Purpose | One-time task | Recurring task |
| Execution | Runs once at a specified future time | Runs repeatedly according to a schedule |
| Queue/table inspection | `atq` | `crontab -l` |
| Remove scheduled work | `atrm JOB_ID` | Edit the crontab; `crontab -r` removes the entire table |
| Background daemon | `atd` | `cron` |

## Absolute paths in scheduled jobs

Scheduled jobs may have a limited or different `PATH` and working directory. Prefer full command paths and explicit file paths.

Example:

```cron
* * * * * /usr/bin/date > /tmp/cron-test.txt
```

Find executable paths with:

```bash
which date
which uname
```

## Useful verification commands

```bash
systemctl is-active atd
systemctl is-enabled atd

systemctl is-active cron
systemctl is-enabled cron

atq
crontab -l

cat /tmp/at-test.txt
cat /tmp/cron-test.txt
cat /tmp/daily-task.txt
```

## Cleanup reminder

- Remove pending test `at` jobs that you no longer need.
- Remove the test cron entries.
- Keep output files if you need them as evidence, or remove them manually if they are no longer required.

---

**End of Lab — Linux Job Scheduling & Lifecycle Management**
