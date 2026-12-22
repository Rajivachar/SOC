# Sentinel | Windows Security Monitor

Sentinel is a Python dashboard for reviewing Windows sign-ins, Microsoft Defender threat detections, and system performance in one place. It reads Windows event logs and highlights activity worth investigating, such as repeated failed sign-ins or changes to real-time protection.

## What you can review

- Successful and failed sign-ins, including account names and source IP addresses when available
- Threats detected by Microsoft Defender and the actions it took
- CPU, memory, disk, and network usage when the optional `psutil` package is installed

## Quick start

1. Install Python 3.10 or later on Windows 10 or 11.
2. Run `Start.cmd` and keep the terminal open. The launcher tries to install `psutil` on first use.
3. If the browser doesn't open after **Dashboard ready** appears, double-click `Open Dashboard.cmd` using the same Windows account.

Windows must have logon auditing enabled to record sign-ins. Reading the Security log may require administrator access.

## Local data

Sentinel saves 24-hour JSONL exports and up to 30 days of security event history in SQLite under `%LOCALAPPDATA%\SentinelV3`. Keep these files out of GitHub because they may contain usernames, IP addresses, and file paths.
