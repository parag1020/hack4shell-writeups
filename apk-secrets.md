# APK Secrets

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Reversing (Medium, 197 pts)

## Challenge

A small Android app claims its flag verifier is safe because it lives in native code. Inspect the APK, trace how the app checks your input, and recover the accepted flag. Submit it in the format `HSCTF{...}`.

Hint: Follow the Java-to-JNI call into `libsecrets.so`. The verifier decodes its expected value before comparing it with your input.

## Steps

### Step 1: Unzip the APK

An APK is just a ZIP file:

```
unzip -l secrets.apk
```

This shows `classes.dex`, `classes2.dex`, and three copies of a native library under `lib/arm64-v8a/`, `lib/armeabi-v7a/`, and `lib/x86_64/` — all named `libsecrets.so`.

### Step 2: Find the JNI entry point

```
unzip secrets.apk -d extracted
file extracted/lib/x86_64/libsecrets.so
strings -n 4 extracted/lib/x86_64/libsecrets.so
```

Among the exported symbols is:

```
Java_org_ctf_apksecrets_NativeGate_checkFlag
```

This confirms the Java side calls into native code (via JNI) for the actual flag check, exactly as the hint says.

### Step 3: Spot the embedded secret

The same `strings` output also contains:

```
SFNDVEZ7bmF0aXZlX2NvZGVfaXNfbm90X2FfdmF1bHR9
ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/
```

The second line is the standard base64 alphabet — a dead giveaway that the first line is a base64-encoded value the native code decodes at runtime, rather than a plaintext comparison string.

### Step 4: Confirm with disassembly (optional but solid proof)

```
objdump -d -M intel libsecrets.so
objdump -s -j .rodata libsecrets.so
```

The `.rodata` dump shows the encoded string sitting at offset `0x520` and the base64 alphabet right after it at `0x560`. Inside `checkFlag`, the disassembly shows a manual byte-by-byte lookup loop (lots of `je`/`jae` branches) against that alphabet table — a hand-rolled base64 decoder — confirming the function decodes `0x520` before comparing it to your input.

### Step 5: Decode it

```python
import base64
print(base64.b64decode("SFNDVEZ7bmF0aXZlX2NvZGVfaXNfbm90X2FfdmF1bHR9"))
```

### Step 6: Get the flag

```
HSCTF{....}
```

## What I learned

"It's safe because it's native code" just means the check is a few extra steps away from the Java decompiler — strings, objdump, and a rodata dump still get you there. Hiding a secret as base64 inside a binary only stops someone who never bothers to look at the binary at all.

---

**End**
