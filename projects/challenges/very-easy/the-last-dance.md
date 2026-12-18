# The Last Dance — Hack The Box Writeup

## Objective
_To be accepted into the upper class of the Berford Empire, you had to attend the annual Cha-Cha Ball at the High Court. Little did you know that among the many aristocrats invited, you would find a burned enemy spy. Your goal quickly became to capture him, which you succeeded in doing after putting something in his drink. Many hours passed in your agency's interrogation room, and you eventually learned important information about the enemy agency's secret communications. Can you use what you learned to decrypt the rest of the messages?_
<br>
This write-up solves [The Last Dance](https://app.hackthebox.com/challenges/The%2520Last%2520Dance) from Hack the Box.

## Tools
* `Python`

## Procedure
1. **Extract the files from the archive:**
* Encrypt output: `out.txt`
* Encryption script written in Python: `source.py`

2. **Analyze the code function:**
    The challenge instantiates `ChaCha20.new()` twice using the exact same key and iv (nonce)—once for `message` and once for `FLAG`. Because the (`key`, `nonce`) pair is reused from counter 0, both plaintexts are XORed against the exact same keystream—a classic 'two-time pad' flaw.:
    * First on a hardcoded, known plaintext (`message`).
    * Second on the secret `FLAG`.
    Because the cipher state is never re-initialized with a fresh nonce, both plaintexts are XORed against the exact same keystream—a classic "two-time pad" flaw.

3. **Find the keystream:**
    Since XOR is reversible, you can extract the keystream directly from the known message and apply it to the encrypted flag:
    * Recover the keystream: Keystream = Known_plaintext XOR Known_ciphertext
    * Decrypt the flag: Flag = Cipher_flag XOR Keystream

4. **Write the decryption script:**
    Full code available on [GitHub](https://github.com/adael2/htb/blob/main/Labs/Challenges/TheLastDance.py)
    ```py
    known_message = (
        b"Our counter agencies have intercepted your messages and a lot "
        b"of your agent's identities have been exposed. In a matter of "
        b"days all of them will be captured"
    )

    # XOR known plaintext and ciphertext to get the keystream
    keystream = bytes(a ^ b for a, b in zip(enc_message, known_message))

    # XOR encrypted flag with the keystream
    flag = bytes(a ^ b for a, b in zip(enc_flag, keystream))
    ```

5. **Retrieve the flag:**
   Run the script to decode the contents of `out.txt` and reveal the flag `flag.decode()`.


## Findings
The flag was successfully recovered by applying the XOR to the known message and getting the keystream.

## Conclusion
While ChaCha20 itself is a modern, cryptographically secure cipher used in protocols like TLS 1.3 and WireGuard, this challenge demonstrates that even strong algorithms fail completely when implemented improperly—specifically when a nonce is reused.