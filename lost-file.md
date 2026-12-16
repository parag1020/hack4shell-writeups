# Lost file

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Forensics (Easy, 100 pts)

## Challenge

Something went wrong with an image file. It was supposed to contain something important, but it refuses to open. Hint: the image may be broken, but the file still remembers what it is.

## Steps

### Step 1: Download the attachment

The file `corrupt.jpg` downloads fine but no image viewer will open it — every app reports it as invalid or corrupted.

### Step 2: Inspect the raw bytes

Open the file in a hex editor (or dump the first bytes in a script) and look at the very start of the file.

A valid JPEG must begin with the SOI marker `FF D8`, immediately followed by the start of the next marker (commonly `FF DB` for a quantization table). In this file, the first three bytes were `00 00 00` instead of `FF D8 FF` — the signature had been zeroed out.

### Step 3: Confirm the rest of the file is intact

Scanning further into the file, the later markers (DQT, SOF0, DHT, SOS) were all present and correctly formed with their `FF` prefixes untouched. Only the very first marker bytes were damaged — "the file still remembers what it is."

### Step 4: Patch the header

Fix just the first three bytes of the file back to `FF D8 FF`, leaving everything else untouched, and save it as a new file.

### Step 5: Open the fixed image

The repaired file now opens normally as a standard image, with the flag rendered as text on it.

### Step 6: Get the flag

```
H4S-CTF{....}
```

## What I learned

A file can be "corrupted" in only a few bytes. Before assuming data is lost, check whether just the header/signature is damaged — the rest of the structure (and the content) may be completely fine.

---

**End**
