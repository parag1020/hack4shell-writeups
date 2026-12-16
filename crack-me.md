# Crack me

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Reversing (Easy, 100 pts)

## Challenge

An ARM64 binary checks an identity. The hint mentions one small operation on every character.

## Steps

### Step 1: Identify the binary

```bash
file crackme
```

### Step 2: Search the strings

The `not_the_flag` strings are decoys.

```bash
strings crackme
```

### Step 3: Dump the read-only data

There are 21 scrambled bytes at offset `0xc60`.

```bash
objdump -s -j .rodata crackme
```

### Step 4: Find the operation

A single-byte XOR fits the hint. The key `0x5A` gives readable text.

### Step 5: Decode

```bash
python3 -c "d=open('crackme','rb').read(); print(bytes(b^0x5a for b in d[0xc60:0xc75]))"
```

### Step 6: Get the flag

You get the flag here:

```
H4S-CTF{....}
```

## What I learned

Try single-byte XOR on suspicious data.

---

**End**
