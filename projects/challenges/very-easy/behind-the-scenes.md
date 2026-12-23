# Behind the scenes — Hack The Box Writeup

## Objective
_After struggling to secure our secret strings for a long time, we finally figured out the solution to our problem: Make decompilation harder. It should now be impossible to figure out how our programs work!_

This write-up solves [Behind the scenes](https://app.hackthebox.com/challenges/Behind%2520the%2520Scenes) from Hack the Box.

## Tools
* `Ghidra`
* `strings`

## Procedure
1. **Initial Reconnaissance:**
   First, after unzipping the challenge archive, I ran `strings` on the binary to look for readable text:
   ```text
   strings ./behindthescenes
   # Result
   ...
   HTB{ %s }
   ...
   ```

   This shows that the flag is formatted dynamically and its value replaces `%s` at runtime.

2. **Open in Ghidra:**
   Next, I imported the binary into Ghidra and ran the default auto-analysis to inspect the `main` function.

   ![Create a project](../../assets/images/challenges/1-Behind-the-scenes.PNG)

   ![Open CodeBrowser](../../assets/images/challenges/2-Behind-the-scenes.PNG)

   ![Open File](../../assets/images/challenges/3-Behind-the-scenes.PNG)

   ![Analyze the code](../../assets/images/challenges/4-Behind-the-scenes.PNG)

3. **UD2 Invalid Opcode Exception:**
   The developer inserted `UD2` (Undefined Instruction) opcodes inside `main` to break static decompilation and hide the rest of the function. At runtime, the program registers a `SIGILL` signal handler via `sigaction`; every time the CPU hits `UD2` and raises an illegal instruction exception, the handler catches it, advances the instruction pointer (`RIP`) by `2 bytes`, and continues execution normally.

   ![UD2](../../assets/images/challenges/5-Behind-the-scenes.PNG)

4. **Disassembling the Hidden Code:**
   In Ghidra's Listing view, we can patch the `UD2` instructions with `NOP`s (or select the raw bytes right after each `UD2` and press the `D` key to disassemble them) to reveal the hidden instructions and restore the decompiled output.

5. **Analyzing the `strncmp` Calls:**
   Once the hidden code is revealed, we find four `strncmp` calls that validate the input in 3-character chunks:
   ```c
   iVar2 = strncmp(*(char **)(*(long *)(unaff_RBP + -0xb0) + 8), "***", 3);
   ```
   Inspecting the remaining `strncmp` calls in order reveals all four segments needed to reconstruct the flag.

## Findings
Sensitive information (the flag) was hardcoded in segments inside the binary and protected only with basic anti-decompilation tricks (`UD2` + `SIGILL` handler), which can be bypassed through static analysis.

## Conclusion
This challenge demonstrates the risk of embedding sensitive data directly inside compiled binaries. Relying on anti-decompilation obfuscation is security through obscurity and does not prevent reverse engineers from recovering hardcoded secrets.