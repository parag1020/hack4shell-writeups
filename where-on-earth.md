# Where on Earth?

> **Solved by:** DR.5TR4NG3.exe ([**Parag Patel**](https://www.linkedin.com/in/paragpatel-soc))  
> **Team name:** AV3NG3RS.exe  
> **Site:** [av3ng3rs-exe.vercel.app](https://av3ng3rs-exe.vercel.app/)

**Category:** OSINT (Easy, 75 pts)

## Challenge

While reviewing an old operative's travel logs, a snapshot was recovered of a retired interceptor standing guard over a French roundabout. Identify the town where this aircraft is permanently grounded to trace the agent's last known route.

Flag format: `HSCTF{Town-Name}`

## Steps

### Step 1: Look closely at the image

The photo shows a camouflaged delta-wing jet mounted nose-up on a tilted pole, standing on a grassy roundabout. A blue "turn right" traffic sign and small painted figures sit near the base. Houses and trees surround the roundabout, suggesting a small town rather than a city.

### Step 2: Identify the aircraft

The delta wing, French roundels, and grey-green camouflage point to a **Dassault Mirage III**. Several French towns are known to display retired Mirage jets as roundabout monuments.

### Step 3: Search for Mirage roundabout monuments in France

Searched for towns with a Mirage III mounted on a traffic circle. Three real candidates came up:

- **Orange** — Mirage III on an entrance roundabout near the former Air Base 115.
- **Montélimar** — Mirage IIIB-1 no. 233 on the Rond-point de Villepré.
- **Saint-Amand-Montrond (Cher)** — Mirage IIIB no. 243 on the roundabout of the Orval bypass, donated to the town by the French army.

### Step 4: Match the setting

The image's quiet, leafy, small-town roundabout with houses behind the grass fit **Saint-Amand-Montrond** better than Orange's busy entrance roundabout or Montélimar's commercial-zone setting. Local hiking guides even refer to this junction as the "rond-point de l'Avion" (the Airplane Roundabout).

### Step 5: Confirm the location

Checked the coordinates near the Mirage III B/243 waymark in Saint-Amand-Montrond on Street View — the camouflaged jet on its tilted pole, the blue roundabout sign, and the surrounding houses matched the challenge photo.

### Step 6: Build the flag

```
HSCTF{Saint-Amand-Mont......}
```

### Step 7: Get the flag

```
HSCTF{....................}
```

## What I learned

A static aircraft on a roundabout is a recognizable OSINT marker — matching the airframe type first (delta wing, camouflage, roundels) narrows the candidate towns before any location needs to be guessed outright.

---

**End**
