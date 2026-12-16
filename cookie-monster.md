# Cookie Monster

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Web Exploitation (Easy)

## Challenge

The page says: “Welcome! Something sweet might be stored in your browser.”

## Steps

### Step 1: Open the challenge page

Visit `https://hack4shell.vercel.app/challenges/cookie-monster`. The page shows a cookie image and a hint, but no flag.

### Step 2: Follow the hint

The hint points to browser cookies. Check the alternate `/cookie-monster` path on the same host and inspect the response cookies.

### Step 3: Find the flag cookie

The alternate path sets a `secret_flag` cookie. Its value is URL-encoded.

### Step 4: Decode the cookie

URL-decode the `secret_flag` value to reveal the flag.

### Step 5: Get the flag

The flag is:

```
H4S-CTF{.................}
```

## What I learned

Pay attention to challenge hints and inspect cookies on alternate paths; different routes on one host can behave differently.

---

**End**
