# Cyber Security Assignment #04
## Offline Password Cracking Analysis with Hashcat & John the Ripper

> ⚠️ Conducted strictly in a controlled, local, and safe lab environment (Kali Linux VM) for educational purposes only. No unauthorized or illegal activity was performed.

**Sample password used:** `password123`
**Wordlist used:** `/usr/share/wordlists/rockyou.txt`

---

## Setup

```bash
sudo apt update
```

---

## Task 1: Hash Generation & Identification

Generate an MD5 hash from a sample password and save it to a file:

```bash
echo -n "password123" | md5sum | awk '{print $1}' > md5hash.txt
```

View the generated hash:

```bash
cat md5hash.txt
```

**Output:**
```
482c811da5d5b4bc6d497ffa98491e38
```

Identify the hash type:

```bash
hashid 482c811da5d5b4bc6d497ffa98491e38
```

**Result:** Consistent with MD5 (128-bit hash).

---

## Task 2: Offline Cracking with John the Ripper

Run a dictionary attack using the rockyou.txt wordlist:

```bash
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt md5hash.txt
```

Show the cracked result:

```bash
john --show --format=raw-md5 md5hash.txt
```

**Output:**
```
?:password123
1 password hash cracked, 0 left
```

---

## Task 3: Offline Cracking with Hashcat

> Note: In a VM without GPU passthrough, Hashcat's OpenCL GPU backend is unavailable
> ("No devices found"). Fixed by enabling the Rusticl CPU driver via the
> `RUSTICL_ENABLE=llvmpipe` environment variable.

Check available compute devices:

```bash
RUSTICL_ENABLE=llvmpipe clinfo
```

Run dictionary attack (Straight mode `-a 0`, MD5 mode `-m 0`):

```bash
RUSTICL_ENABLE=llvmpipe hashcat -m 0 -a 0 md5hash.txt /usr/share/wordlists/rockyou.txt --force
```

Show the cracked result:

```bash
RUSTICL_ENABLE=llvmpipe hashcat -m 0 md5hash.txt --show
```

**Output:**
```
482c811da5d5b4bc6d497ffa98491e38:password123
Recovered........: 1/1 (100.00%) Digests (total), 1/1 (100.00%) Digests (new)
Speed.#01........: 20047 H/s
```

---

## Bonus: Advanced Hashcat Techniques

> Reference material provided by instructor (Farzeen Ali) — additional Hashcat attack modes explored beyond the core assignment scope.

### Check Devices

```bash
RUSTICL_ENABLE=llvmpipe hashcat -I
```

Lists detected compute devices/drivers. Confirmed the CPU (llvmpipe via Rusticl) as the active device since this lab runs inside a VM without GPU passthrough.

### Mask Attack (Targeted Brute Force)

Mask attack tries all combinations of a specific **pattern** instead of a full wordlist — useful when the password structure is known.

```bash
RUSTICL_ENABLE=llvmpipe hashcat -m 0 -a 3 md5hash.txt '?l?l?l?l?d?d' --force --potfile-disable
```

- `-a 3` = mask attack mode
- `?l?l?l?l?d?d` = pattern: 4 lowercase letters + 2 digits (i.e. 6-character passwords only)

**Result:** `Exhausted` — the hash was **not** cracked, because `password123` is 11 characters long and does not fit this 6-character mask. This demonstrates an important limitation of mask attacks: they only succeed when the guessed pattern matches the real password's structure, unlike dictionary attacks which are length-independent as long as the password exists in the wordlist.

### Wordlist + Rules (Mutations)

Rule files apply automated mutations (capitalization, appended digits, symbol substitution, etc.) to each wordlist entry, greatly increasing coverage without manually listing every variation.

```bash
RUSTICL_ENABLE=llvmpipe hashcat -m 0 -a 0 md5hash.txt /usr/share/wordlists/rockyou.txt -r /usr/share/john/rules/best64.rule --force --potfile-disable
```

> Note: On this system, `best64.rule` was located at `/usr/share/john/rules/best64.rule` (found via `find / -name "best64.rule" 2>/dev/null`), not the default Hashcat rules path.

**Result:**
```
Guess.Mod........: Rules (/usr/share/john/rules/best64.rule)
Speed.#01........: 671.0 kH/s
Recovered........: 1/1 (100.00%) Digests (total), 1/1 (100.00%) Digests (new)
```
The password `password123` was cracked again — this time at **671 kH/s**, over 30x faster than the plain dictionary attack (~20 kH/s), since rule-based candidate generation is more efficient on this device.

### Benchmark (Device Performance)

Benchmark mode measures raw hashing throughput for a given algorithm — it does not target any hash file or attempt to crack anything; it only reports system speed.

```bash
RUSTICL_ENABLE=llvmpipe hashcat -b -m 0
```

**Result:**
```
Speed.#01........: 40669.8 kH/s
```
The CPU (llvmpipe) achieved ~40.6 million MD5 hashes per second, indicating the theoretical maximum cracking speed for MD5 on this device.

---

## Task 4: Security Analysis & Countermeasures

### Why offline attacks succeed on weak/unsalted hashes
- **No salting** — identical passwords always produce identical hashes, enabling precomputed dictionary/rainbow-table attacks.
- **Fast hashing algorithm** — MD5 is designed for speed, not security (~20,000 H/s achieved on CPU alone).
- **Weak/common passwords** — `password123` exists in standard wordlists like `rockyou.txt`.
- **Offline nature** — no rate-limiting, lockout, or CAPTCHA restricts attack attempts.

### Remediation techniques
- **Salting** every password before hashing.
- **Use slow, purpose-built algorithms**: bcrypt, Argon2, or scrypt — never MD5/SHA-1/SHA-256 for password storage.
- **Enforce high-entropy password policies** (length, complexity, blocklists, passphrases).
- **Enable MFA** as a second layer of defense.
- **Rate limiting / account lockout** for online-facing systems.

---

## Conclusion

This lab demonstrated how quickly a weak, unsalted MD5 hash can be recovered offline using both John the Ripper and Hashcat with a standard wordlist. Additional attack modes (mask attack and rule-based mutations) further showed how attack strategy affects success rate and speed — dictionary/rule-based attacks succeeded regardless of password length, while a mismatched mask attack failed entirely. The benchmark result (~40.6 million MD5 hashes/second on CPU alone) illustrates just how quickly a determined attacker could exhaust a weak keyspace. Together, these results reinforce the importance of salted, computationally expensive hashing algorithms (bcrypt/Argon2) combined with strong password policies and MFA for real-world systems.

