# The Scrambled Relay

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Reversing (Medium, 200 pts)

## Challenge

Each character is masked and moved. The original index decides both.

## Steps

### Step 1: Identify the binary

```bash
file relay
```

### Step 2: Disassemble the check

Use Ghidra or an ARM64 objdump.

```bash
aarch64-linux-gnu-objdump -d relay
```

### Step 3: Read the loop

For index `i` from 0 to 22, the position is `(5*i) % 23` and the mask is `(0x37 + 11*i) & 0xFF`.

### Step 4: Find the target bytes

The 23 expected bytes are at offset `0xd10`.

### Step 5: Reverse it

```python
t = open('relay','rb').read()[0xd10:0xd10+23]
print(bytes(t[5*i % 23] ^ ((0x37 + 11*i) & 255) for i in range(23)))
```

### Step 6: Get the flag

You get the flag here:

```
H4S-CTF{....}
```

## What I learned

For shuffle and mask checks, follow the original index.

---

**End**
