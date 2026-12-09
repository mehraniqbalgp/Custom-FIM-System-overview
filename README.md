> **Project overview.** This is a public overview of this project. The full source code is kept in a private repository.

# Custom Python File Integrity Monitoring (FIM) Application

This application acts as a lightweight, custom replacement for Wazuh's FIM module. It demonstrates the core concepts of centralized security monitoring with a Manager-Agent architecture.

## Architecture

- **Manager (`manager/manager.py`)**: A centralized TCP server that receives events from agents, parses them against a defined rule set (`rules.json`), outputs alerts to the console, and generates an industry-standard JSON log file (`alerts.log`) ready for ingestion by SIEM tools like Splunk or ELK.
- **Agent (`agent/agent.py`)**: A lightweight script deployed on endpoints. It uses the `watchdog` library to monitor specific directories (e.g., `/var/www/html`) in real-time. It computes MD5/SHA256 hashes and generates unified diffs when file modifications occur, sending these as structured JSON payloads to the Manager.

## Features Included

- Real-time directory monitoring (Creation, Modification, Deletion).
- State-tracking for files to compute `md5_before` and `md5_after`.
- **Exact File Diffs**: Captures and reports the exact lines modified in a file.
- **Rules Engine**: Easily configurable `rules.json` on the manager to trigger alerts based on specific file paths or event types.
- **SIEM-Ready Logging**: Outputs all evaluated events as single-line JSON objects to `alerts.log`.

## Deployment Instructions

### Prerequisites
Both the Manager and Agent require Python 3 and the `watchdog` library.
```bash
pip3 install -r requirements.txt
```

### 1. Start the Manager
On your Manager OS (e.g., Ubuntu server):
1. Navigate to the `manager` directory.
2. Review and customize `rules.json` if necessary.
3. Run the manager:
```bash
python3 manager.py
```
*The manager will listen on `0.0.0.0:9999`.*

### 2. Start the Agent
On your Agent OS (e.g., Kali Linux):
1. Navigate to the `agent` directory.
2. Open `agent.py` and modify `MANAGER_HOST = '127.0.0.1'` to the IP address of your Manager OS.
3. Run the agent:
```bash
python3 agent.py
```

### 3. Test the Workflow
1. In a new terminal on the Agent, create a file:
```bash
sudo touch /var/www/html/test_fim.txt
```
2. Modify the file:
```bash
sudo bash -c 'echo "This is a test file" > /var/www/html/test_fim.txt'
```
3. Modify it again to generate a diff:
```bash
sudo bash -c 'echo "Adding another line!" >> /var/www/html/test_fim.txt'
```

### 4. Review the Logs
Check the terminal output of your Manager. You will see alerts indicating exactly what changed, the before/after hashes, and the unified diff.
Check `manager/alerts.log` for the raw JSON events generated, which are industry-standard and can be parsed by any modern SIEM.
