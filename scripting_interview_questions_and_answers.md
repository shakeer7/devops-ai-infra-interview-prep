# Scripting Interview Questions & Answers

A complete reference guide covering 26 scripting, automation, and programming interview questions across Python, Bash, and PowerShell.

### 1. What scripting languages and tools do you use for infrastructure automation and operational tasks?

* **Languages:**

  * **Bash / Shell:** Quick Linux system administration, log parsing, file operations, and CI/CD pipeline steps.

  * **Python:** Complex automation, REST API integrations, cloud SDKs (Boto3 for AWS, Azure SDK), data processing, and building CLI tools.

  * **PowerShell:** Windows Server administration, Active Directory management, and Windows service/task automation.

* **Automation & IaC Tools:** Terraform (infrastructure provisioning), Ansible (configuration management), Jenkins / GitHub Actions / GitLab CI (orchestration), and Docker/Kubernetes CLI tools.

### 2. What is the difference between a list and a tuple in Python? Give an example.

| Feature | List (`[]`) | Tuple (`()`) | 
| ----- | ----- | ----- | 
| **Mutability** | Mutable (can be modified after creation) | Immutable (cannot be changed after creation) | 
| **Performance** | Slightly slower, uses more memory | Faster, uses less memory | 
| **Hashability** | Not hashable (cannot be dictionary keys) | Hashable (if elements are immutable; can be dict keys) | 
| **Use Case** | Collections of items that change over time | Fixed data, coordinates, database records | 

**Example:**

```python
# List (mutable)
servers = ["web-01", "web-02"]
servers.append("web-03")  # Valid

# Tuple (immutable)
ports = (80, 443)
# ports[0] = 8080  # Raises TypeError: 'tuple' object does not support item assignment
```

### 3. Are you familiar with the Global Interpreter Lock (GIL) in Python and its concurrency implications?

Yes. The **GIL** is a mutex in CPython (the standard Python interpreter) that allows only **one thread to execute Python bytecode at a time**, even on multi-core processors.

* **CPU-bound tasks:** Multithreading does **not** achieve true parallelism because threads contend for the GIL. Use the `multiprocessing` module (separate processes, each with its own GIL) or C-extensions (like NumPy) to utilize multiple CPU cores.

* **I/O-bound tasks:** Multithreading and `asyncio` work very well because the GIL is released during blocking I/O operations (network calls, file reads, database queries).
  *(Note: Newer Python versions like 3.13+ introduced experimental free-threaded builds without the GIL).*

### 4. Do you have experience with Python, Bash or Shell scripting?

*(Sample interview response)*
"Yes, I use Bash and Python regularly in my day-to-day operations. I use **Bash** for lightweight Linux tasks like log parsing, service health checks, cron jobs, and CI/CD glue scripts. When a task requires complex error handling, JSON/YAML parsing, API calls, or interacting with cloud providers like AWS via Boto3, I use **Python** for better readability, maintainability, and cross-platform support."

### 5. Explain list, tuple, set and dictionary in Python.

* **List (`[1, 2, 3]`):** Ordered, mutable collection that allows duplicate elements.

* **Tuple (`(1, 2, 3)`):** Ordered, immutable collection that allows duplicate elements.

* **Set (`{1, 2, 3}`):** Unordered, mutable collection of **unique** elements (no duplicates); great for membership testing and mathematical set operations (union, intersection).

* **Dictionary (`{"host": "db01", "port": 5432}`):** Ordered (Python 3.7+), mutable collection of **key-value pairs** where keys must be unique and immutable.

### 6. Give examples of how Python is used in DevOps.

1. **Cloud Automation:** Provisioning, tagging, and cleaning up unused AWS/Azure/GCP resources using SDKs (e.g., `boto3`).

2. **CI/CD Pipelines:** Writing custom build, test, and deployment scripts, or interacting with Jenkins/GitHub/GitLab APIs.

3. **Configuration Management:** Writing custom Ansible modules and dynamic inventory scripts.

4. **Monitoring & Alerting:** Scraping metrics, parsing logs, and sending automated alerts to Slack, Teams, or PagerDuty.

5. **Infrastructure Testing:** Writing automated compliance and smoke tests using `pytest` or `testinfra`.

### 7. Have you used PowerShell for Windows administration and automation?

*(Sample interview response)*
"Yes, I have used PowerShell for automating Windows Server administration, including managing Windows services (`Get-Service`, `Restart-Service`), scheduled tasks, Active Directory users/groups, IIS websites, and executing remote commands across multiple servers using PowerShell Remoting (`Invoke-Command` over WinRM)."

### 8. How do you call a REST API using Python?

Using the `requests` library (the industry standard) or the built-in `urllib.request`.

```python
import requests

url = "https://api.example.com/v1/servers"
headers = {"Authorization": "Bearer YOUR_TOKEN", "Accept": "application/json"}

try:
    response = requests.get(url, headers=headers, timeout=10)
    response.raise_for_status()  # Raises an HTTPError for 4xx/5xx responses
    data = response.json()
    print(data)
except requests.exceptions.RequestException as e:
    print(f"API request failed: {e}")
```

### 9. How do you check whether a file exists in a directory using Bash?

Use the `-f` test operator (checks if it exists and is a regular file) or `-e` (checks if any file/directory/symlink exists).

```bash
FILE="/var/log/app.log"

if [[ -f "$FILE" ]]; then
    echo "File exists."
else
    echo "File does not exist."
fi
```

### 10. How do you enforce versioning and backward compatibility for automation scripts and documentation across multiple teams?

1. **Version Control & Semantic Versioning (SemVer):** Store scripts and docs in Git and tag releases using `MAJOR.MINOR.PATCH` (e.g., `v2.1.0`).

2. **Branch Protection & Code Reviews:** Require Pull Requests, peer reviews, and automated linting/testing in CI before merging.

3. **Backward Compatibility Practices:**

   * Avoid removing or renaming CLI flags/parameters abruptly; introduce new optional flags with sensible defaults.

   * Use **deprecation warnings** for at least one release cycle before removing old behavior.

   * Pin versions in downstream pipelines (e.g., referencing `v1.x` instead of `main`).

4. **Docs-as-Code:** Keep documentation (`README.md`, `CHANGELOG.md`) in the same repository as the scripts so updates are enforced in the same PR.

### 11. How do you structure modular Python codebases versus basic operational utility scripts?

* **Basic Operational Utility Script:**

  * A single `.py` file with `argparse` for CLI arguments, `logging` for output, a `main()` function, and an `if __name__ == "__main__":` guard.

* **Modular Python Codebase:**

  * Organized as an installable package with clear separation of concerns:

    ```text
    my_automation/
    ├── pyproject.toml       # Dependencies & build config
    ├── README.md
    ├── src/
    │   └── my_automation/
    │       ├── __init__.py
    │       ├── cli.py       # Entry point / CLI parsing
    │       ├── config.py    # Environment & config loading
    │       ├── api.py       # External API clients
    │       └── utils.py     # Reusable helper functions
    └── tests/               # Unit & integration tests (pytest)
    ```

### 12. How does exception handling work in Python?

Python uses `try`, `except`, `else`, and `finally` blocks to catch and handle runtime errors gracefully:

* `try`: Code that might raise an exception.

* `except`: Handles specific exceptions.

* `else`: Runs only if no exception occurred in `try`.

* `finally`: Always runs (used for cleanup like closing files or DB connections).

```python
try:
    result = 10 / int(input("Enter a number: "))
except ValueError:
    print("Invalid input! Please enter a valid integer.")
except ZeroDivisionError:
    print("Cannot divide by zero.")
else:
    print(f"Result is {result}")
finally:
    print("Execution completed.")
```

### 13. How would you rate yourself in Python?

*(Sample interview response — adjust to your actual level)*
"I would rate myself around **7.5 to 8 out of 10** for DevOps and automation use cases. I am very comfortable with core data structures, OOP, exception handling, file/API handling, writing clean modular scripts, and using libraries like `requests`, `boto3`, and `pytest`. I'm continuously deepening my expertise in advanced areas like asynchronous programming (`asyncio`) and performance profiling."

### 14. How would you schedule a Python script with cron?

1. Open the crontab editor: `crontab -e`

2. Add a cron entry using **absolute paths** for both the Python interpreter and the script, and redirect output to a log file.

**Example (runs every day at 2:30 AM):**

```cron
30 2 * * * /usr/bin/python3 /opt/scripts/backup.py >> /var/log/backup.log 2>&1
```

### 15. What is the difference between a function and a lambda in Python?

* **Function (`def`):** Has a name, can contain multiple statements, docstrings, and annotations, and is reusable across the codebase.

* **Lambda (`lambda`):** An anonymous, single-expression inline function that implicitly returns the result of that expression. Best used for short, one-off operations (e.g., sorting keys, `map()`, `filter()`).

```python
# Regular function
def square(x):
    return x * x

# Lambda function
square_lambda = lambda x: x * x
```

### 16. What script have you created, and what was its use case?

*(Sample interview response — tailor to your real project)*
"I created a **Python + Boto3 automated cleanup script** scheduled via AWS Lambda/EventBridge.

* **Use Case:** Our non-production AWS accounts were accumulating unattached EBS volumes and outdated snapshots, driving up monthly cloud costs.

* **Implementation:** The script scanned all regions for unattached EBS volumes older than 14 days and snapshots older than 30 days (excluding those with a `DoNotDelete` tag), logged their details, deleted them, and sent a summary report to our DevOps Slack channel.

* **Impact:** Reduced monthly storage costs by ~25% and eliminated manual cleanup."

### 17. What types of loops does Python have?

Python has two types of loops:

1. **`for` loop:** Iterates over a sequence (list, tuple, string, dictionary, range, or any iterable).

2. **`while` loop:** Repeats as long as a given boolean condition remains `True`.

*(Both support `break`, `continue`, and an optional `else` clause that runs if the loop finishes without hitting `break`.)*

### 18. Write a Bash script to check a service's status, restart it if it failed, and re-verify the status.

```bash
#!/bin/bash

SERVICE="${1:-nginx}"

if systemctl is-active --quiet "$SERVICE"; then
    echo "[OK] $SERVICE is running."
else
    echo "[WARN] $SERVICE is not running. Attempting restart..."
    sudo systemctl restart "$SERVICE"
    sleep 2

    if systemctl is-active --quiet "$SERVICE"; then
        echo "[SUCCESS] $SERVICE restarted and is now running."
    else
        echo "[ERROR] Failed to restart $SERVICE!"
        exit 1
    fi
fi
```

### 19. Write a Fibonacci series for 8 terms.

```python
def fibonacci(n):
    a, b = 0, 1
    series = []
    for _ in range(n):
        series.append(a)
        a, b = b, a + b
    return series

print(fibonacci(8))
# Output: [0, 1, 1, 2, 3, 5, 8, 13]
```

### 20. Write a log-rotation script.

```bash
#!/bin/bash

LOG_FILE="/var/log/myapp/app.log"
ARCHIVE_DIR="/var/log/myapp/archive"
MAX_SIZE=10485760  # 10 MB in bytes
RETENTION_DAYS=7

mkdir -p "$ARCHIVE_DIR"

if [[ -f "$LOG_FILE" ]]; then
    FILE_SIZE=$(stat -c%s "$LOG_FILE")
    if (( FILE_SIZE >= MAX_SIZE )); then
        TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
        cp "$LOG_FILE" "$ARCHIVE_DIR/app_${TIMESTAMP}.log"
        : > "$LOG_FILE"  # Truncate active log file without breaking open file descriptors
        gzip "$ARCHIVE_DIR/app_${TIMESTAMP}.log"
        echo "Rotated and compressed $LOG_FILE"
    fi
fi

# Delete archived logs older than retention period
find "$ARCHIVE_DIR" -type f -name "*.gz" -mtime +"$RETENTION_DAYS" -delete
```

### 21. Write a script that accepts integers, sorts them and handles invalid input.

```python
def sort_integers():
    raw_input = input("Enter integers separated by spaces: ").split()
    numbers = []
    invalid_inputs = []

    for item in raw_input:
        try:
            numbers.append(int(item))
        except ValueError:
            invalid_inputs.append(item)

    if invalid_inputs:
        print(f"Warning: Ignored invalid inputs: {invalid_inputs}")

    numbers.sort()
    print(f"Sorted integers: {numbers}")

if __name__ == "__main__":
    sort_integers()
```

### 22. Write a script that identifies whether user input is an integer, string or another type.

```python
import ast

def identify_input():
    user_input = input("Enter any value: ").strip()

    try:
        # Safely evaluate Python literals (int, float, bool, list, dict, etc.)
        evaluated = ast.literal_eval(user_input)
        print(f"Input '{user_input}' is of type: {type(evaluated).__name__}")
    except (ValueError, SyntaxError):
        print(f"Input '{user_input}' is of type: str")

if __name__ == "__main__":
    identify_input()
```

### 23. Write a shell script to monitor disk or CPU utilization and trigger an alert if it crosses 80%.

```bash
#!/bin/bash

THRESHOLD=80
EMAIL="ops-team@example.com"

# Check root disk utilization
DISK_USAGE=$(df / | awk 'NR==2 {print $5}' | sed 's/%//')

# Check CPU utilization (100 - idle%)
CPU_USAGE=$(top -bn1 | grep "Cpu(s)" | awk '{print int(100 - $8)}')

if (( DISK_USAGE > THRESHOLD )); then
    MSG="ALERT: Disk usage on $(hostname) is at ${DISK_USAGE}% (Threshold: ${THRESHOLD}%)"
    echo "$MSG"
    # echo "$MSG" | mail -s "Disk Alert on $(hostname)" "$EMAIL"
fi

if (( CPU_USAGE > THRESHOLD )); then
    MSG="ALERT: CPU usage on $(hostname) is at ${CPU_USAGE}% (Threshold: ${THRESHOLD}%)"
    echo "$MSG"
    # echo "$MSG" | mail -s "CPU Alert on $(hostname)" "$EMAIL"
fi
```

### 24. Write code to check whether a string is a palindrome.

```python
def is_palindrome(text: str) -> bool:
    # Normalize: lowercase and keep only alphanumeric characters
    cleaned = "".join(ch.lower() for ch in text if ch.isalnum())
    return cleaned == cleaned[::-1]

print(is_palindrome("Racecar"))  # True
print(is_palindrome("Hello"))    # False
```

### 25. Write code to reverse a string.

```python
# Method 1: String slicing (most Pythonic)
s = "DevOps"
reversed_s = s[::-1]
print(reversed_s)  # "spOveD"

# Method 2: Using reversed() and join()
reversed_s2 = "".join(reversed(s))
print(reversed_s2)  # "spOveD"
```

### 26. You have 10 physical servers, each running two EXE applications, one scheduled task and one Windows service. How would you automate stopping and starting all of them with a single click?

Use **PowerShell Remoting (`Invoke-Command` over WinRM)**—or **Ansible** (`win_service`, `win_scheduled_task`, `win_shell`)—wrapped in a single script (or triggered via a Jenkins job / desktop `.bat` shortcut).

**PowerShell Example (`Manage-Servers.ps1`):**

```powershell
param (
    [ValidateSet("Stop", "Start")]
    [string]$Action = "Stop"
)

$Servers = @("Server01", "Server02", "Server03", "Server04", "Server05",
             "Server06", "Server07", "Server08", "Server09", "Server10")

Invoke-Command -ComputerName $Servers -ArgumentList $Action -ScriptBlock {
    param($Act)
    $ServiceName = "MyWindowsService"
    $TaskName    = "MyScheduledTask"
    $Apps        = @("AppOne", "AppTwo")
    $AppPaths    = @("C:\Apps\AppOne.exe", "C:\Apps\AppTwo.exe")

    if ($Act -eq "Stop") {
        Disable-ScheduledTask -TaskName $TaskName -ErrorAction SilentlyContinue
        Stop-ScheduledTask -TaskName $TaskName -ErrorAction SilentlyContinue
        Stop-Service -Name $ServiceName -Force -ErrorAction SilentlyContinue
        foreach ($app in $Apps) {
            Stop-Process -Name $app -Force -ErrorAction SilentlyContinue
        }
        Write-Output "$env:COMPUTERNAME: Stopped all components."
    }
    elseif ($Act -eq "Start") {
        Start-Service -Name $ServiceName
        Enable-ScheduledTask -TaskName $TaskName
        foreach ($path in $AppPaths) {
            Start-Process -FilePath $path
        }
        Write-Output "$env:COMPUTERNAME: Started all components."
    }
}
```

*For a true "single-click" experience, create a desktop shortcut pointing to `powershell.exe -ExecutionPolicy Bypass -File "C:\Scripts\Manage-Servers.ps1" -Action Stop` (and another for `Start`), or expose it as a one-click job in Jenkins/Rundeck.*