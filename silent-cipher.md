# The Silent Cipher

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Crypto (Easy, 100 pts)

## Challenge

RSA values `n`, `e` and `c` are given. The story says the message was sent without wrapping (no padding).

## Steps

### Step 1: Read the values

Note that `e = 3` and that `c` is much shorter than `n`.

### Step 2: Find the weakness

If m³ is smaller than `n`, the modulus does nothing and `c` equals m³.

### Step 3: Take the integer cube root

Paste `c` from the challenge file into this script.

```python
c = 0  # paste c here
lo, hi = 0, 1 << (c.bit_length() // 3 + 2)
while lo < hi:
    m = (lo + hi + 1) // 2
    if m**3 <= c:
        lo = m
    else:
        hi = m - 1
print(lo**3 == c)
print(lo.to_bytes((lo.bit_length() + 7) // 8, 'big'))
```

### Step 4: Verify

`True` confirms an exact cube root, and the bytes are the flag.

### Step 5: Get the flag

You get the flag here:

```
H4S-CTF{....}
```

## What I learned

Small exponents without padding break RSA.

---

**End**
