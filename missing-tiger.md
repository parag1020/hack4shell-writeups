# The Missing Tiger

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Forensics (Easy, 100 pts)

## Challenge

A normal-looking tiger photo hides a message. The hint says to look beyond its pixels.

## Steps

### Step 1: Check the file type

```bash
file tiger.jpg
```

### Step 2: Read the metadata

Look through every field. The comment field holds an unusual string.

```bash
exiftool tiger.jpg
```

### Step 3: Identify the encoding

The string uses only Base64 characters and ends with `=`.

### Step 4: Decode it

This prints the flag.

```bash
exiftool -b -Comment tiger.jpg | base64 -d
```

### Step 5: Get the flag

You get the flag here:

```
H4S-CTF{....}
```

## What I learned

Check metadata before trying heavier steganography tools.

\---

**End**

