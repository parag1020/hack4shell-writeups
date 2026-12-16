# Vallejo '69

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Crypto (Easy, 100 pts)

## Challenge

A 1969 letter to a newspaper editor ends with a row of strange symbols. The flag format is `TEXT_YEAR`.

## Steps

### Step 1: Collect the clues

The title, the year, the demand to print and the crossed-circle signature point to the Zodiac killer.

### Step 2: Pick the cipher

The letter from 1969 matches the Z408 cipher, a homophonic substitution cipher.

### Step 3: Get the solved key

Find the published Z408 symbol-to-letter table (dCode has a Zodiac tool).

### Step 4: Map the symbols

Replace each symbol with its letter, from left to right.

### Step 5: Build the flag

Join the text with the year in the required format.

### Step 6: Get the flag

You get the flag here:

```
H4S-CTF{....}
```

## What I learned

Story clues often name the cipher. Homophonic ciphers use several symbols for one letter.

---

**End**
