# The Needle — Hack The Box Writeup

## Objective
Perform a security assessment on a device firmware image to identify potential vulnerabilities and sensitive data exposure.
<br>
This write-up solves [The Needle](https://app.hackthebox.com/challenges/The%2520Needle) from Hack the Box.

## Tools
* `binwalk`
* `telnet`

> **Note:** Telnet is not pre-installed on Parrot OS. You can install it with:
> ```bash
> sudo apt update && sudo apt install telnet -y
> ```

## Procedure
1. **Extract the filesystem from the firmware:**
```bash
binwalk -e firmware.bin
```

2. **Search for credentials or login-related scripts:**
```bash
grep -rn "login"
```

3. **Identify hardcoded user reference:**
   The search revealed a compromised/hardcoded user (`Device_Admin`) inside `telnetd.sh`:
```bash
squashfs-root/etc/scripts/telnetd.sh:9  telnetd -l "usr/sbin/login" -u Device_Admin:$sign
```

4. **Inspect `squashfs-root/etc/scripts/telnetd.sh`:**
   Reviewing the script revealed the file path where the `$sign` variable (password) is stored:
```text
/etc/config/find
```

5. **Retrieve the password:**
   Inspecting the referenced file path exposed the plaintext password for `Device_Admin`.

6. **Authenticate via Telnet and capture the flag:**
```bash
telnet <ip> <port>
# login: [user]
# password: [password]
ls
cat flag.txt
```

## Findings
Sensitive information (the flag) was retrieved from the server by authenticating via Telnet using hardcoded credentials found in the firmware.

## Conclusion
Analyzing firmware with tools like Binwalk enables security analysts to uncover hardcoded credentials and sensitive data that could allow attackers to gain unauthorized access to internal servers. Therefore, organizations should avoid storing plaintext credentials in firmware and disable insecure services like Telnet.