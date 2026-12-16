# Lost Developer

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** OSINT (Medium, 200 pts)

## Challenge

A developer named "mirequill" from a US based AI company vanished after allegedly leaking confidential information. Find him.

Hint: Sometimes the past reveals more than the present. What is "past" means here?

## Steps

### Step 1: Search the username

A plain web search for `"mirequill"` turns up a public GitHub account:

```
github.com/mirequill
```

### Step 2: Look at their repos

The account has one public repository:

```
github.com/mirequill/pywatchdog
```

Labelled as "A Dummy Opensource Project."

### Step 3: Think about the hint

"The past reveals more than the present" points at git **history**, not just the current files shown on the GitHub UI. A repo's commit history can still hold files or values that were later removed or changed.

### Step 4: Check for committed secrets

Browsing the repo's files directly (not just what's rendered), there's a `.env` file still sitting in the repository:

```
github.com/mirequill/pywatchdog/blob/main/.env
```

### Step 5: Read the secret

The `.env` file contains a hardcoded secret the developer accidentally committed:

```
SERVICE_API_SECRET=HSCTF{....}
```

### Step 6: Get the flag

```
HSCTF{....}
```

## What I learned

GitHub's web UI only shows you the current state of a repo — but `git` itself never really forgets. Secrets committed once (even in a "dummy" test project) stay recoverable unless history is rewritten, which is exactly what the flag text is hinting at.

---

**End**
