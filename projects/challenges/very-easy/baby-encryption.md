# BabyEncryption — Hack The Box Writeup

## Objective
_You are after an organised crime group which is responsible for the illegal weapon market in your country. As a secret agent, you have infiltrated the group enough to be included in meetings with clients. During the last negotiation, you found one of the confidential messages for the customer. It contains crucial information about the delivery. Do you think you can decrypt it?_
<br>
This write-up solves [BabyEncryption](https://app.hackthebox.com/challenges/BabyEncryption) from Hack the Box.

## Tools
* `Python`

## Procedure
1. **Extract the files from the archive:**
* Encrypt message: `msg.enc`
* Encryption script written in Python: `chall.py`

2. **Analyze the encryption function:**
* Focus on the affine cipher formula: `(123 * char + 18) % 256`

3. **Find the modular multiplicative inverse:**
    Since `123` is an odd number (coprime to `256`), it has a modular inverse modulo `256`, which is `179`:
    ```text
    123 x 179 = 22017
    22017 % 256 = 1
    ```

4. **Write the decryption script:**
    Full code available on [GitHub](https://github.com/adael2/htb/tree/main/Labs/Challenges/BabyEncryption.py)
    ```py
    def decryption(msg):
        # Convert the hex string to bytes
        data_bytes = bytes.fromhex(msg)
        # Convert the bytes to a list of integers
        array = list(data_bytes)
        result = ""
        # Calculate the modular inverse of 123 modulo 256
        inverse = pow(123, -1, 256)
        for num in array:
            # Use the modular inverse to decrypt the number
            key = (inverse * (num - 18)) % 256
            # Convert the decrypted number back to a character and append it to the result string
            result += chr(key)
        return result
    ```

5. **Retrieve the flag:**
   Run the script to decode the contents of `msg.enc` and reveal the flag.


## Findings
The flag was successfully recovered by reversing the affine cipher `(123 * char + 18) % 256` using modular arithmetic.

## Conclusion
Analyzing the source code allows us to understand the underlying cryptographic logic. This challenge was straightforward once you understand how the modular multiplicative inverse works, though real-world implementations use far more complex algorithms to protect sensitive data.