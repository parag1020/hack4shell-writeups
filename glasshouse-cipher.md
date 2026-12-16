# Glasshouse Cipher

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Reversing (Hard, 400 pts)

## Challenge

A changing mask and a byte rotation protect the message.

## Steps

### Step 1: Disassemble the binary

```bash
file glasshouse
aarch64-linux-gnu-objdump -d glasshouse
```

### Step 2: Recover the state update

`state = state*0x19660d + 0x3c6ef35f` (32-bit), with seed `0x00c0ffee`.

### Step 3: Recover the byte transform

XOR the byte with a counter `k` (start `0x63`, step `0x1d`) and `state >> 16`, then rotate left by 3.

### Step 4: Find the target bytes

The 29 expected bytes are at offset `0xcd0`.

### Step 5: Invert it

Rotate right by 3, then apply the same masks.

```python
t = open('glasshouse','rb').read()[0xcd0:0xcd0+29]
s, k, out = 0xc0ffee, 0x63, []
for x in t:
    s = (s*0x19660d + 0x3c6ef35f) & 0xffffffff
    r = ((x >> 3) | (x << 5)) & 0xff
    out.append(r ^ k ^ ((s >> 16) & 0xff))
    k = (k + 0x1d) & 0xff
print(bytes(out))
```

### Step 6: Get the flag

You get the flag here:

```
H4S-CTF{....}
```

## What I learned

Reproduce the generator exactly, then undo the operations in reverse order.

---

**End**
