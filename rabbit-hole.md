# Rabbit Hole

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Misc (Easy, 100 pts)

## Challenge

A long encoded string. The hint says to decode again and again.

## Steps

### Step 1: Decode hex

The text contains only hex characters. Use CyberChef `From Hex`.

### Step 2: Decode Base32

The result uses capitals, digits 2 to 7 and `=`. Use `From Base32`.

### Step 3: Decode Base64

The next layer has mixed case. Use `From Base64`.

### Step 4: Apply ROT47

The result is printable symbols. `ROT47` turns it into flag-shaped text.

### Step 5: Apply ROT13

The prefix starts with `UFPGS`, a ROT13 form. `ROT13` gives the flag.

### Step 6: Get the flag

You get the flag here:

```
H4S-CTF{....}
```

## What I learned

Identify each layer by its alphabet.

---

**End**
