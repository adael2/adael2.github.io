# Hunting License — Hack The Box Writeup

## Objective
_STOP! Adventurer, have you got an up-to-date relic hunting license? If you don't, you'll need to take the exam again before you'll be allowed passage into the spacelanes!_

This write-up solves [Hunting License](https://app.hackthebox.com/challenges/Hunting%2520License) from Hack The Box.

## Tools
* `Ghidra`
* `strings`
* `file`
* `ldd`
* `Python`

## Procedure

1. **Initial Reconnaissance:**
   After unzipping the challenge archive, I ran `strings` on the binary to look for readable text:
   ```bash
   strings license
   ```
   ```text
   ...
   PasswordNumeroUno
   0wTdr0wss4P
   G{zawR}wUz}r
   ...
   ```
   This revealed several interesting strings that looked like potential passwords or obfuscated data.

2. **Run the Program Locally:**
   Executing the binary locally prompted a series of questions:
   * **First password:** Easy to identify from the `strings` output: `PasswordNumeroUno`.
   * **Second password:** Entering `0wTdr0wss4P` as-is failed, and the program hinted that it needed to be reversed. Entering `P4ssw0rdTw0` worked.
   * **Third password:** Not immediately readable in plain text, so I opened the binary in Ghidra for static analysis.

   ![The program](../../assets/images/challenges/1-Hunting-license.PNG)

3. **Static Analysis in Ghidra:**
   I imported the binary into Ghidra and ran the default auto-analysis to inspect the `main` and `exam` functions.
   
   ![XOR](../../assets/images/challenges/2-Hunting-license.PNG)

   Inside the decompiled code, I noticed an XOR operation with `0x13` applied to a variable (`t2`), so I inspected its memory contents.

4. **Decoding `t2` with Python:**
   While `strings` only displayed `G{zawR}wUz}r`, Ghidra showed the full byte sequence including trailing non-printable/punctuation characters (`G{zawR}wUz}r.222.`). I extracted the hex bytes and wrote a quick Python snippet to reverse the XOR operation:
   
   ![t2](../../assets/images/challenges/3-Hunting-license.PNG)

   ```python
   cipher = bytes.fromhex("477b7a6177527d77557a7d727f323232")
   print("".join(chr(b ^ 0x13) for b in cipher))
   # Output: ThirdAndFinal!!!
   ```

5. **Remote Exam:**
   With all three passwords recovered, I connected to the remote instance using `netcat` (`nc`) to take the exam:
   ```bash
   nc <ip> <port>
   ```
   * **Questions 1 & 2 (Architecture and binary type):** Answered using `file license`.
   * **Question 3 (Linked libraries):** Answered using `ldd license`.
   * **Questions 4 & 5 (Function names / internal details):** Answered using the symbol tree and decompiler in Ghidra.
   * **Remaining questions:** Answered using the three passwords recovered in the previous steps.

   ![The exam](../../assets/images/challenges/4-Hunting-license.PNG)

## Findings
After answering all the binary analysis questions and submitting the three recovered passwords, the remote service returned the flag.

## Conclusion
This challenge demonstrates the risk of embedding sensitive data directly inside compiled binaries. Simple obfuscation techniques—such as reversing strings or applying a single-byte XOR—do not prevent reverse engineers from recovering hardcoded secrets.
