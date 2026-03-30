# OSS Audit Project – Shell Scripting Portfolio

## Student Information

* **Name:** Shivang Saini
* **Registration no.:** 24BSA10306
* **Course:** Open Source Software (OSS)
* **Faculty:** Dr. Adarsh Patel
* **Semester:** Winter 2026
* **Slot:** B22
---

## Project Setup

This project is built for a GNU/Linux environment using Bash. It shows how shell scripting can help with system checks, automation, security review, log parsing, and documenting open source values.

---

## What’s Included

The repository has **five Bash scripts** that perform the following tasks:

1. Inspect system and environment details
2. Verify installed packages and kernel info
3. Audit disk usage and permissions for key directories
4. Search and summarize log file entries
5. Create a user-driven Open Source manifesto file

---

## Required Tools

These utilities should be installed on your Linux system:

* `bash`
* `coreutils` (`ls`, `du`, `date`, etc.)
* `grep`
* `awk`
* `dpkg` (for Debian-based systems)
* `uname`
* `whoami`

Install them with:

```bash
sudo apt update
sudo apt install coreutils grep awk dpkg
```

---

## Scripts Overview

### `system_report.sh`

Displays a concise system report, including:

* kernel version
* Linux distribution
* current user
* uptime
* current date/time

It uses Bash command substitution and formatted output.

---

### `package_inspector.sh`

Checks whether the current kernel package is installed. It uses conditional logic and `dpkg` to verify packages, then prints a short explanation tied to open source philosophy.

---

### `disk_permission_audit.sh`

Audits important system folders to show directory permissions and disk usage. It loops through directories, checks metadata with `ls -ld`, and reports storage sizes via `du -sh`.

---

### `log_hunter.sh`

Scans a specified log file for a keyword and summarizes the results. The script accepts input, validates the file, and counts recent log entries matching the search term.

---

### `manifesto_generator.sh`

Generates a text file containing a custom Open Source manifesto. It prompts the user for input, adds a timestamp, and writes the content to a file named like `manifesto_<username>.txt`.

---

## How to Run

1. Clone the repository or copy the files locally.

```bash
git clone <repository_url>
cd <repository_folder>
```

2. Make the scripts executable.

```bash
chmod +x *.sh
```

3. Run the scripts.

```bash
./system_report.sh
./package_inspector.sh
./disk_permission_audit.sh
./log_hunter.sh /var/log/syslog ERROR
./manifesto_generator.sh
```

---

## Notes

* `package_inspector.sh` is designed for Debian-based systems because it uses `dpkg`.
* `log_hunter.sh` must be given a valid path to an existing log file.
* `manifesto_generator.sh` saves its output to a timestamped manifesto file.

---

## Learning Goals

* Use Bash to inspect Linux systems
* Automate routine checks with shell scripts
* Apply loops, conditionals, and user input handling
* Work with logs, permissions, and package tools
* Practice open source ideas through scripting

---

## References

* GNU Project – Free Software Definition
* Open Source Initiative
* *The Cathedral and the Bazaar* – Eric S. Raymond
* *The Linux Command Line* – William Shotts

---

## Conclusion

This project showcases how Linux and Bash scripting can be used for **efficient system auditing and automation**, reflecting the true power of open-source software.

---
