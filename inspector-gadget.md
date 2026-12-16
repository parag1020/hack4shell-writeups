# Inspector Gadget

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Web (Easy, 100 pts)

## Challenge

**Platform:** Hack4Shell — Genesis 2026  
**URL:** [https://hack4shell.vercel.app/challenges/inspector](https://hack4shell.vercel.app/challenges/inspector)

The challenge hint says to inspect the server's response headers. The flag is in a custom header.

## Steps

### Step 1: Read the challenge hint

The page says the response headers may contain something unusual, pointing to header inspection rather than the page body.

### Step 2: Inspect the response headers

Check the headers for the challenge URL. The cached response shows `x-vercel-cache: HIT` and does not include the custom flag header.

### Step 3: Check the alternate challenge path

The same challenge is available at `/inspector`. Inspecting that response shows `x-vercel-cache: MISS` and the custom `x-h4s-trace` header.

### Step 4: Get the flag

Read the flag value from `x-h4s-trace`:

```
H4S-CTF{....................}
```

## What I learned

Read HTTP response headers when a challenge points to them. In this challenge, comparing the cache status on its two paths revealed the response containing the custom flag header.

---

**End**
