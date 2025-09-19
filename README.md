# SOC-Toolkit

A curated collection of scripts, queries, and tools that I use and have developed to automate and streamline Security Operations Center (SOC) processes.

## Contents

### 📜 Scripts
*   **`log-parser.py`**: A Python script to parse and summarize specific firewall logs. (Description of what it does)
*   **`user-account-audit.ps1`**: A PowerShell script to audit active user accounts in an AD environment.

### 🔍 Query Library
*   **`Azure-Sentinel/`**: Directory for KQL (Kusto Query Language) hunting queries.
  *   `Suspicious-PowerShell-Execution.kql` - Detects obfuscated and encoded PowerShell commands.
*   **`Splunk/`**: Directory for SPL (Splunk Search Processing Language) queries.
  *   `Multiple-Failed-Logons.spl` - Hunts for brute-force attack patterns.

### ⚙️ Utilities
*   **`ioc-formatter.py`**: A tool to take a list of IOCs and format them for blocklist ingestion.

## Getting Started

### Prerequisites
*   Python 3.8+
*   PowerShell 5.1+

### Installation
1.  Clone this repository:
    ```bash
    git clone https://github.com/YourGitHubUsername/SOC-Toolkit.git
    ```
2.  Navigate to the script directory and install required Python modules:
    ```bash
    pip install -r requirements.txt
    ```

## Usage

Examples for how to run your scripts.

**To run the log parser:**
```bash
python scripts/log-parser.py -f input.log
