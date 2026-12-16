# Corrupted JPEG

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Forensics

## Challenge

The file `corrupt.jpg` does not open.

## Steps

### Step 1: Inspect the first bytes

```bash
xxd corrupt.jpg | head
```

### Step 2: Compare with the JPEG signature

A JPEG starts with `FF D8 FF`, but this file starts with `00 00 00`.

### Step 3: Repair a copy

```bash
cp corrupt.jpg fixed.jpg
printf '\xff\xd8\xff' | dd of=fixed.jpg bs=1 conv=notrunc
```

### Step 4: Open the image

The flag is written on the repaired picture.

### Step 5: Get the flag

You get the flag here:

```
H4S-CTF{....}
```

## What I learned

Check magic bytes when a file will not open.

---

**End**
