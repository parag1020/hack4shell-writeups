# Mr. Robot

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Web (Easy, 100 pts)

## Challenge

The challenge is part of Hack4Shell — Genesis 2026. The hint about robots points to the platform's `robots.txt`, where the flag is hidden and encoded twice with Base64.

## Steps

### Step 1: Check robots.txt on the CTF platform

The challenge description mentions “robots” and CyberChef for decoding, suggesting the platform's `/robots.txt` file.

```bash
curl -s https://hack4shell-ctf.vercel.app/robots.txt
```

The response includes a comment containing the encoded flag:

```
# Robot's Flag: RGVjb2RlIGFnYWluIC0gU0RSVExVTlVSbnRTTUdJd2RGTmZSR2x6UXpCMlpYSXpaRjloTWpkb05Ea3dmUT09
```

### Step 2: Decode the Base64 string twice

Decode the comment's Base64 value once to get another Base64 string, then decode that result:

```bash
# First decode
echo "RGVjb2RlIGFnYWluIC0gU0RSVExVTlVSbnRTTUdJd2RGTmZSR2x6UXpCMlpYSXpaRjloTWpkb05Ea3dmUT09" | base64 -d
# Output: Decode again - SDRTLUNURntSMGIwdFNfRGlzQzB2ZXIzZF9hMjdoNDkwfQ==

# Second decode
echo "SDRTLUNURntSMGIwdFNfRGlzQzB2ZXIzZF9hMjdoNDkwfQ==" | base64 -d
# Output: H4S-CTF{.................................}
```

### Step 3: Get the flag

The flag is:

```
H4S-CTF{...........................}
```

## What I learned

Check `robots.txt` when a challenge hints at robots, and decode encoded text in the indicated number of layers.

---

**End**
