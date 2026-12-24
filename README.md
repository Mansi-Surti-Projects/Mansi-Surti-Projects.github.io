# Detecting failed sudo attempts on macOS with Splunk Cloud

## Objective
Simulate repeated failed `sudo` password attempts on my own MacBook Pro, then detect them in Splunk.

## Tools
macOS Terminal, Splunk Cloud Platform (trial)

## Steps
1. Entered wrong passwords deliberately using `sudo -k` and `sudo ls`.
2. Exported the log:
   ```
   log show --predicate 'process == "sudo"' --info --last 1h --style syslog > ~/Desktop/sudo_log.txt
   ```
3. Uploaded the file to Splunk Cloud.
4. Searched for failures:
   ```
   source="*sudo_log*" "incorrect password"
   ```
5. Charted them on a dashboard:
   ```
   source="*sudo_log*" "incorrect password" | timechart count
   ```
6. Created a scheduled alert (every 5 minutes, more than 0 results), confirmed it triggered, then disabled it.

## Findings
The search returned [NUMBER] matching events. This was a controlled test that I ran myself, not a real attack.

## How I would investigate a real alert
- Identify the user account, device and time of the attempts.
- Check whether a successful `sudo` command followed the failures.
- Confirm with the user whether it was them.
- If not, escalate, contain the device and reset the password.

## MITRE ATT&CK
T1110 (Brute Force)

## Limitations
The log was uploaded once, so the alert searched all time. A live setup would forward logs continuously, search a recent window and use a higher threshold.

## Screenshots
Add your redacted screenshots here.
