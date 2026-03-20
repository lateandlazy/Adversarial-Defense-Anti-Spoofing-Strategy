# 🛡️ Adversarial Defense & Anti-Spoofing Strategy

> **Platform:** Parametric Insurance for Gig / Delivery Workers  
> **Hackathon:** Guidewire DEVTrails 2026 — Phase 1  
> **Threat:** Coordinated GPS-Spoofing Fraud Ring

---

## 🚨 The Problem We Are Solving

Imagine 500 delivery workers sitting at home. They open a GPS-spoofing app on their phone, set their fake location to a flooded area of the city, and immediately trigger an automatic insurance payout — without ever stepping outside.

Our system pays out based on **where a worker is**, not on paperwork. This is what makes it fast and fair. But it also means if someone fakes their location, the system pays them instantly.

**One person doing this = small problem. 500 people doing this together = the entire insurance pool is drained in hours.**

This document explains exactly how our platform detects and stops this.

---

## 🧠 Our Core Philosophy: "Proof of Presence"

A GPS coordinate is just a number. Any app can fake a number.

So instead of asking **"What does the GPS say?"**, our system asks a harder question:

> **"Is this human physically present at the location they are claiming — and can they prove it continuously, not just once?"**

To answer that, we use **5 independent layers** checked **continuously every 2 minutes** for the entire duration of the claim. A fraudster has to beat all 5 layers, all the time, simultaneously. In practice, this is nearly impossible.

---

## ⚠️ Why One-Time Checks Are Not Enough

This is a critical design decision that most systems get wrong.

```
❌ Wrong thinking:  "Verify once when claim is submitted"
✅ Right thinking:  "Keep verifying every 2 minutes throughout the entire claim"
```

**The attack a one-time check invites:**

> Step 1 → Fraudster walks to bike parked outside     ✅ BLE check passes  
> Step 2 → Submits insurance claim                    ✅ Claim triggered  
> Step 3 → Walks back inside, sits on bed              
> Step 4 → GPS spoofing app continues running         ✅ Money paid out  

One-time checks are defeated with a 10-second walk. Our system closes this by running **silent background verification every 2 minutes** for as long as the claim is active.

---

## 🔐 The 5-Layer "Proof of Presence" Security Stack

```
GATE 1 → BLE Hardware Tethering     → Is the worker physically with their vehicle right now?
    ↓ passes
GATE 2 → OS Integrity Check         → Is the phone being manipulated?
    ↓ passes
GATE 3 → Network Triangulation      → Do real-world cell towers confirm the location?
    ↓ passes
GATE 4 → Sensor Fusion              → Does the phone's physics match a moving worker?
    ↓ passes
GATE 5 → Graph-Based Ring Detection → Is a coordinated fraud group at work?
```

All 5 gates run at claim submission AND silently every 2 minutes after that.

---

### Layer 1 — BLE Hardware Tethering + Vehicle Beacon GPS 🪖
**"The worker must stay physically with their vehicle for the entire claim"**

**How it works:**

Every company-issued delivery bike has two things embedded in it:

1. A **Bluetooth Low Energy (BLE) beacon** — the worker's phone must stay within 10 metres of the bike at all times during a live claim  
2. A **small independent GPS tracker** inside the vehicle beacon — this GPS belongs to the bike, not the phone, and cannot be controlled by any app on the phone

The system cross-checks **three things simultaneously:**

```
Phone GPS location
      +
Vehicle beacon GPS location
      +
BLE handshake (phone within 10m of vehicle)

All three must agree. If any one disagrees → Instant rejection.
```

**The Continuous Check in Action:**

```
Minute 0   → BLE ✅  Beacon GPS ✅  Phone GPS ✅  → Claim active
Minute 2   → BLE ✅  Beacon GPS ✅  Phone GPS ✅  → Still valid
Minute 4   → BLE ❌  Worker walked home from bike → CLAIM FLAGGED
```

**Simple Example:**

> Raju walks to his bike, triggers the claim, then walks back inside to sit at home. At Minute 4, our system checks the BLE signal. His phone is now 50 metres from the bike. BLE drops instantly. Claim is flagged.

**Why carrying the beacon home does not work:**

The beacon is bolted to the **bike frame**, not the helmet. You cannot carry your bike to bed. Even if someone somehow brought the beacon inside, their phone's cell towers (Layer 3) would still show they are at home, not at the claimed flood zone.

**Rollout Plan:**

| Phase | Timeline | Action |
|-------|----------|--------|
| Phase 1 | Day 1 | BLE tags bolted to bike frame at worker onboarding (~₹200 per tag) |
| Phase 2 | Month 2 | Independent GPS tracker embedded in vehicle beacon |
| Phase 3 | Month 6 | Tamper alert if beacon is removed or destroyed |

**If Layer 1 fails at any point during the claim → Claim is immediately frozen.**

---

### Layer 2 — OS Integrity Check 📱
**"Is the phone itself being tampered with?"**

**How it works:**

Before processing any claim, our app silently scans the device for:

- "Mock Location" or "Fake GPS" enabled in Developer Settings
- Rooted Android device or Jailbroken iPhone
- Known GPS spoofing apps installed (e.g., Fake GPS GO, Hola VPN with location spoofing)

**Simple Example:**

> Priya downloads a free "Fake GPS" app from the Play Store and sets her location to a flood zone. The moment she opens our insurance app, Layer 2 detects the fake GPS app is installed. Claim rejected before it even starts.

**Why this matters:**

This single check eliminates the **majority of casual fraudsters** who are just using a basic spoofing tool. It takes less than 1 second and costs nothing to run.

---

### Layer 3 — Network Triangulation 📡
**"Do real cell towers confirm where the worker is?"**

**How it works:**

A GPS spoofing app can fake the GPS coordinate on the phone. But it **cannot move the phone closer to a real cell tower.**

Our system cross-checks the claimed GPS location against:
- The IDs of real cellular towers the phone is physically connected to
- The names of nearby Wi-Fi networks (SSIDs) visible to the phone

**Simple Example:**

> Amit claims his GPS shows him in Andheri West (a flood zone). But his phone is pinging cell towers in Borivali, 20 km away.
>
> Our system sees: **GPS says Andheri. Cell towers say Borivali. Mismatch detected.**

**Why a fraudster cannot beat this:**

You cannot move a cell tower with an app. Physical infrastructure is the ground truth. Even if a fraudster uses a VPN to mask their IP address, the cell tower IDs their SIM card is talking to cannot be faked without specialized hardware that no delivery worker fraud ring possesses.

---

### Layer 4 — Sensor Fusion (Physics Check) ⚙️
**"Does the phone's physics match someone actually riding through bad weather?"**

**How it works:**

Every smartphone has built-in sensors: accelerometer, gyroscope, and barometer. These measure **physical reality** — and no GPS spoofing app can inject fake data into hardware sensors.

Our system reads these sensors continuously and checks:

| Sensor | Genuine Worker Riding | Fraudster at Home | Fraudster on Parked Bike |
|--------|-----------------------|-------------------|--------------------------|
| **Accelerometer** | Engine vibration, road bumps | Near-zero, perfectly still | Zero vibration — engine is off |
| **Barometer** | Altitude changes over flyovers | Completely flat | Completely flat, not moving |
| **Gyroscope** | Micro-rotations from riding | Phone lying still on desk | Barely any movement |

**The "Parked Bike" Attack — Closed:**

A smart fraudster might think: *"Fine. I will just sit on my bike outside and spoof my GPS."*

This does not work. A **parked, engine-off bike** has zero engine vibration, zero altitude change, and near-zero gyroscope movement. Our sensors immediately distinguish between:

```
Genuine worker riding in rain  →  Messy, noisy, vibrating sensor data  ✅
Fraudster on parked bike       →  Silent, flat, completely still data   ❌
```

**Simple Example:**

> Deepak sits on his parked bike outside and spoofs his GPS to a storm zone. His accelerometer shows zero vibration for 40 minutes. His barometer shows he has not moved at all. A real rider in Mumbai traffic shows constant noise from engine and road. Deepak is flagged immediately.

---

### Layer 5 — Graph-Based Ring Detection 🕸️
**"Is a coordinated group committing fraud together?"**

**How it works:**

Even if a single fraudster somehow passes Layers 1-4, this layer zooms out and looks at the **pattern of all claims together**, not just one individual.

We flag suspicious patterns like:

- **Location Clustering:** 50+ workers all claiming the exact same 500-metre zone within 1 hour
- **Shared Accounts:** Multiple accounts linked to the same bank account or UPI ID
- **Device Sharing:** Multiple worker accounts using the same phone or IP address
- **History Spike:** A zone with zero claims for months suddenly generating 200 claims in 20 minutes

**Simple Example:**

> A Telegram group sends a message: *"Everyone fake your location to Zone 7B right now, payout is ₹500."*
>
> Even if each individual worker's claim looks clean, our system sees 300 claims from the same small zone in 18 minutes — a pattern that has never happened before. **The entire ring is flagged at once.**

**Why this is the final safety net:**

A fraud ring is organized. Organization creates patterns. Patterns are detectable even when individual fraud is hidden. This layer catches the **ring organizer** and shuts down the **entire group at once.**

---

## 🔒 The Complete Attack Chain — Every Door Is Now Closed

| What the Fraudster Tries | Why It Fails |
|--------------------------|--------------|
| Sit at home, spoof GPS | BLE fails — not near bike |
| Walk to bike for 10 seconds, then go home | Continuous check catches BLE drop at Minute 2 |
| Sit on parked bike outside, spoof GPS | Sensor fusion catches zero vibration on stationary bike |
| Actually ride bike around neighbourhood | Congratulations — you are now doing your job 😄 |
| Do all this with 500 friends simultaneously | Ring detection flags the coordinated group pattern |

**The core insight:**

> The only way to successfully pass all 5 layers is to **actually be a genuine delivery worker riding their bike in bad weather.**
>
> At that point it is not fraud — it is a legitimate claim, and the worker **deserves to be paid.**

---

## 📊 The Fraud Risk Score

We do not use a simple pass/fail system. Every layer contributes to a **Fraud Risk Score** from 0 to 100.

```
Layer 1 (BLE + Beacon) fails at ANY point  →  Instant Hard Reject. No score needed.

If Layer 1 passes throughout, scoring begins:

  Layer 2 (OS Check) fails          →  +40 points
  Layer 3 (Network) fails           →  +35 points
  Layer 4 (Sensors) fails           →  +20 points
  Layer 5 (Ring Detection) flags    →  +30 points  (stacks on top of others)
```

| Score | Decision | Action |
|-------|----------|--------|
| 0 – 25 | ✅ Low Risk | Auto-approve. Payout released immediately. |
| 26 – 60 | ⚠️ Medium Risk | Step-up: Worker asked to record a live 360° video. AI verifies background matches claimed weather. |
| 61 + | 🚫 High Risk | Claim frozen. Account flagged. Human review within 4 hours. |

---

## ⚖️ UX Balance — How We Protect Honest Workers

In bad weather, signal drops. A genuine worker in a real flood zone might have poor network, a low battery, or a slightly damaged sensor. We must never punish them for this.

### The 3 Protections Built Into Our System

**Protection 1 — Offline Grace Period**

If a worker's app loses connectivity during a live claim, we keep the claim open for 30 minutes. Once they reconnect, the system re-verifies using stored sensor data from before the dropout. A genuine worker in a storm will have consistent movement data. A fraudster at home will not.

**Protection 2 — Step-Up, Not Shut-Down**

A medium-risk score (26-60) does **not** reject the claim. It triggers a simple Step-Up — we ask the worker to take a 30-second live video of their surroundings. This is a minor inconvenience for a genuine worker and an impossible task for someone faking a location from home.

**Protection 3 — Trust History Multiplier**

Any claim frozen at 61+ is reviewed by a human within 4 hours — never auto-rejected outright. Workers with 12+ months of clean claim history receive a trust multiplier that reduces their score by 15 points, giving long-term honest workers the benefit of the doubt.

---

## 🌧️ Real Scenario Walkthrough — Honest Worker in a Storm

**Meet Raju** — a genuine delivery rider stuck in a heavy rainstorm in Andheri West, Mumbai. He genuinely cannot ride. He opens the app to claim his parametric insurance payout.

This is what happens when our system meets a real, honest worker.

---

### Layer 1 — BLE + Vehicle Beacon GPS ✅

```
Raju is sitting on his bike, sheltering under a bridge.

Phone location        →  Andheri West ✅
Beacon GPS location   →  Andheri West ✅  (bike is right there)
BLE handshake         →  Active ✅        (phone is 30cm from bike)

Minute 0   →  All three agree ✅
Minute 2   →  Still on bike, sheltering ✅
Minute 4   →  Still there ✅

LAYER 1 → PASS
```

---

### Layer 2 — OS Integrity Check ✅

```
Mock Location enabled?    →  No ✅
Phone rooted?             →  No ✅
Fake GPS app installed?   →  No ✅

LAYER 2 → PASS
```

---

### Layer 3 — Network Triangulation ✅

```
Claimed GPS location  →  Andheri West
Cell towers pinging   →  Andheri West towers ✅
Nearby WiFi SSIDs     →  Local Andheri shops and buildings ✅

Everything matches the same neighbourhood.

LAYER 3 → PASS
```

---

### Layer 4 — Sensor Fusion ✅

```
Raju is sheltering but his bike engine was running 
2 minutes ago. Rain is hitting the phone. 
He is shifting his weight nervously.

Accelerometer  →  Light vibration from rain and Raju moving ✅
Barometer      →  Real atmospheric pressure drop detected
                  (classic storm reading) ✅
Gyroscope      →  Small natural movements from a
                  human sitting on a live bike ✅

LAYER 4 → PASS
```

---

### Layer 5 — Ring Detection ✅

```
Claims from Andheri West right now  →  12 workers
Is 12 suspicious?                   →  No — a real storm
                                       affects many workers ✅
Shared bank accounts?               →  No ✅
Same device fingerprint?            →  No ✅
Unusual spike?                      → 12 claims across a
                                       large storm zone is
                                       completely normal ✅

LAYER 5 → PASS
```

---

### 🧾 Raju's Final Score

```
Layer 1 fail  →  +0   (passed)
Layer 2 fail  →  +0   (passed)
Layer 3 fail  →  +0   (passed)
Layer 4 fail  →  +0   (passed)
Layer 5 flag  →  +0   (passed)

TOTAL SCORE   →  0 out of 100
```

### ✅ Result

```
Score = 0  →  AUTO APPROVED

Raju receives his payout in seconds.
No video. No manual review. No questions asked.
He is back to riding as soon as the storm clears.
```

---

### What This Proves

A good fraud system is not just about catching bad actors. It is equally about making sure **honest people never feel punished.**

| Who | What Happened |
|-----|---------------|
| Fraudster sitting at home | ❌ Blocked at Layer 1 |
| Fraudster who walked to bike then went home | ❌ Blocked at Layer 1 continuous check |
| Fraudster sitting on parked bike | ❌ Blocked at Layer 4 |
| 500 people faking the same zone | ❌ Blocked at Layer 5 |
| **Raju — genuinely stuck in a storm** | ✅ **Paid instantly, zero friction** |

> The only way to pass all 5 layers is to actually be a genuine worker in bad weather. At that point, it is not fraud — it is exactly the situation our insurance was built for.

---

## 🗺️ Final Summary

| Layer | What It Checks | What It Catches |
|-------|----------------|-----------------|
| BLE + Beacon GPS (Continuous) | Physical presence with vehicle every 2 min | Walking away after triggering the claim |
| OS Integrity | Phone tampering | Basic GPS spoofing apps |
| Network Triangulation | Cell tower location vs claimed location | GPS coordinate faking |
| Sensor Fusion | Phone physics — vibration, altitude, movement | Sitting still or parked bike |
| Ring Detection | Pattern across all claims | Coordinated fraud groups |

**Our system in one line:**

> *"We made fraud harder than honest work."*

---

*Built for Guidewire DEVTrails 2026 — Phase 1*