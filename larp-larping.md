# Larp Larping

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** OSINT
**Difficulty:** Easy
**Points:** 120
**CTF:** Hack4Shell Origin CTF 2026
**Author:** Aashif

---

## Challenge Description

> Everything in the repository appears to be part of a normal calculator project. The application repo itself looks harmless, but someone appears to have left information behind.

**Hint:**
> Not everything interesting is visible on the surface. Git remembers more than you might expect.

**Resource:** [github.com/aashifm1/larp-challenge](https://github.com/aashifm1/larp-challenge)

---

## Recon

The repo is called `larp-challenge`, and on the surface it's a boring Flask + vanilla JS calculator app named **CalcPro**:

```
configuration/
    flag.txt
    openapi.json
static/
    index.html
    script.js
    styles.css
README.md
app.py
```

`app.py` is just a safe AST-based arithmetic evaluator exposed over `/api/calculate`, and `configuration/flag.txt` at `HEAD` contains:

```
H4S-CTF{just_decoy}
```

The filename and the content both scream "don't trust this one" — and the hint confirms it: *"Git remembers more than you might expect."* Time to stop looking at the working tree and start looking at history.

---

## Digging Into Git History

Cloning the repo and listing **every** commit (not just what's reachable from the current tree state) is the key move here:

```bash
git clone https://github.com/aashifm1/larp-challenge
cd larp-challenge
git log --all --oneline
```

```
db2620c second and final commit
a85e45b Delete real-flag.txt
92afc32 Delete flags.txt
2a783f0 Delete flagss.txt
026bba0 Delete flag.txt
b2f16ec real flag exposed
744df1c Create flagss.txt
dedb73f decoy flag 2
454c0fa decoy flag 1
d32cc50 first commit
```

Several flag-looking files were created **and then deleted**. Deleting a file in a new commit doesn't erase it from history — the blob is still sitting in every earlier commit, which is exactly what the hint is pointing at.

Pulling the content of each deleted file out of the history it was committed in:

```bash
git show 454c0fa:flag.txt      # decoy flag 1
git show dedb73f:flags.txt     # decoy flag 2
git show 744df1c:flagss.txt    # Create flagss.txt
git show b2f16ec:real-flag.txt # "real flag exposed"
```

| Commit message | File | Content |
|---|---|---|
| `decoy flag 1` | `flag.txt` | `H4S-CTF{ju$t_d3c0y}` |
| `decoy flag 2` | `flags.txt` | `H4S-CTF{n0t_a_fl4g}` |
| `Create flagss.txt` | `flagss.txt` | `H4S-CTF{l4rp3r_h1t_f0unD_1n_h34d}` |
| `real flag exposed` | `real-flag.txt` | `H4S-CTF{n0_fl4g}` |
| *(current `HEAD`)* | `configuration/flag.txt` | `H4S-CTF{just_decoy}` |

This is where the challenge's name pays off: it's **"Larp Larping"** — everything is LARPing as the real flag. Four of the five candidates openly admit, in their own plaintext, that they're fake:

- `H4S-CTF{just_decoy}` → literally says decoy
- `H4S-CTF{ju$t_d3c0y}` → same, leetspeak
- `H4S-CTF{n0t_a_fl4g}` → literally says "not a flag"
- `H4S-CTF{n0_fl4g}` → the commit message *claims* "real flag exposed," but the content itself says "no flag" — a deliberate fake-out for anyone who stops at the first dramatic-sounding commit message

The one candidate that **doesn't** sabotage itself is `flagss.txt`:

```
H4S-CTF{l4rp3r_h1t_f0unD_1n_h34d}
```

Read literally: *"larper hit found in head"* — the LARP(er) was caught/found by digging through `HEAD`'s commit history. It's thematically consistent (matches the challenge name and the hint about git remembering things) and, unlike the other four, makes no self-referential claim to be fake.

A final sanity pass confirms there's nothing else hiding — no dangling objects, no extra refs, no stash, no git notes:

```bash
git fsck --full --unreachable --no-reflogs
git reflog --all
git tag; git notes list
git show-ref
```

All clean — the five files above are the complete set of planted flags.

---

## Flag

<details>
<summary>Click to reveal flag</summary>

```
H4S-CTF{l4rp3r_h1t_f0unD_1n_h34d}
```

</details>

---

## Takeaway

`git log` only shows what's currently referenced — but `git log --all` and `git show <commit>:<path>` reveal every blob that was ever committed, even from files that were later deleted. Deleting a file is **not** the same as removing it from history. Always check the full commit log on repos that look "too clean."
