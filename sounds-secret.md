# Sound's Secret

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** Misc (Medium, 150 pts)

## Challenge

We intercepted a strange transmission. It sounds like static, but something tells us there's more to it than meets the ear. Can you see what it's hiding? Submit it in the format `HSCTF{...}`.

Hint: The audio itself is meaningless noise — the real content isn't meant to be heard, it's meant to be seen.

## Steps

### Step 1: Inspect the file

```
file sound_secret.wav
```

This confirms a standard mono WAV file (44.1kHz, 16-bit PCM). Playing it back just produces noisy static — nothing audible stands out.

### Step 2: Recognize the hint

The phrase "can you see what it's hiding" is the giveaway. Audio challenges that explicitly say *see* instead of *hear* almost always point to **spectrogram steganography** — a message or image encoded directly into the frequency content of the audio, invisible to the ear but visible once you plot the signal's spectrogram.

### Step 3: Generate the spectrogram

```python
import numpy as np
from scipy.io import wavfile
import matplotlib.pyplot as plt

rate, data = wavfile.read('sound_secret.wav')
if data.ndim > 1:
    data = data[:, 0]

plt.figure(figsize=(14, 8))
plt.specgram(data, Fs=rate, NFFT=1024, noverlap=512, cmap='inferno')
plt.axis('off')
plt.savefig('spectrogram.png', dpi=200, bbox_inches='tight', pad_inches=0)
```

### Step 4: Read the image

Opening `spectrogram.png` reveals text drawn directly into the frequency spectrum over time — the flag, rendered as a waveform pattern instead of hidden in metadata or file structure.

### Step 5: Get the flag

```
HSCTF{SPECTROGRAMFLAG}
```

## What I learned

Not every secret in a CTF is textual or structural — some are purely visual and only exist in a derived representation of the data (here, a spectrogram). When a challenge nudges you toward "seeing" something in audio, don't bother with waveform analysis or string extraction first — plot the spectrogram immediately.

---

**End**
