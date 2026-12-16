# Secret Hunter

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Forensics (Medium, 200 pts)

## Challenge

A suspicious archive was recovered from an old server. The hint says `strings` will not help.

## Steps

### Step 1: Extract the archive

```bash
unzip challenge.zip -d hunter && cd hunter
```

### Step 2: List hidden files too

```bash
ls -laR
```

### Step 3: Spot the decoys

Several files contain flag-like text that says it is fake or points elsewhere.

### Step 4: Read the hidden config

`.config` has a `CONFIG_TRANSMISSION_CODE` value made only of hex characters.

```bash
cat .config
```

### Step 5: Decode the hex

This prints the real flag.

```bash
grep TRANSMISSION .config | cut -d= -f2 | xxd -r -p
```

### Step 6: Get the flag

You get the flag here:

```
H4S-CTF{....}
```

## What I learned

Obvious flag files can be decoys, so read the dotfiles.

---

**End**
