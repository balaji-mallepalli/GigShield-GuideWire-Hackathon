# 🛡️ GigShield — AI-Powered Parametric Income Insurance for Food Delivery Partners

> **Team:** Survey Corps | **Hackathon:** Guidewire DEVTrails 2026  
> **Persona:** Food Delivery Partners (Zomato / Swiggy)

---

## 🎯 The Problem

India's food delivery partners work in one of the most weather-exposed jobs in the gig economy. A single heavy rainstorm, a sudden curfew, or a severe pollution alert (AQI > 300) can wipe out an entire day's earnings — sometimes more. These workers have no safety net. No sick pay, no employer insurance, no backup.

**GigShield** changes that. We insure the *income* they lose when the world makes it impossible to work — not their vehicles, not their health — just their wages.

---

## 👤 Persona: The Zomato/Swiggy Delivery Partner

**Meet Rajan, 26, Bengaluru.**

- Works 10–12 hours/day, 6 days/week on a Swiggy-contracted two-wheeler
- Earns ₹600–₹900/day, paid weekly by the platform
- Has no savings buffer — misses one day, skips a meal
- Cannot afford monthly insurance premiums; needs week-to-week flexibility
- Speaks Hindi/Kannada; needs a simple, mobile-first experience

**Disruption Scenarios for Rajan:**

| Scenario | Trigger | Income Lost |
|---|---|---|
| Heavy monsoon rain | Rainfall > 35mm in 3 hours | ₹600–900/day |
| Extreme heat | Temperature > 43°C for 4+ hours | ₹400–700/day |
| Severe air pollution | AQI > 300 (Hazardous) | ₹500–800/day |
| Local curfew / riot | Government-issued zone closure | 100% daily earnings |
| Platform outage | Swiggy/Zomato app down > 2 hours | ₹300–500/day |

---

## 💡 Solution Overview: GigShield

GigShield is a **mobile-first, AI-powered parametric insurance platform** built for food delivery gig workers. Key pillars:

1. **Zero paperwork** — no claim filing. Disruptions are detected automatically.
2. **Weekly premiums** — as low as ₹35/week, deducted from platform payout.
3. **Instant payouts** — directly to UPI/bank within 2 hours of a verified trigger.
4. **AI-driven pricing** — premium adjusts weekly based on predicted risk for your zone.

---

## 💳 Weekly Premium Model

Gig workers are paid weekly by their platforms. Our premium model mirrors this exactly.

### How It Works

- Worker selects a **coverage tier** during onboarding (Silver / Gold / Platinum)
- Premium is auto-deducted from their **weekly platform payout** (no separate payment)
- Coverage resets every Monday 00:00 IST

### Pricing Tiers

| Tier | Weekly Premium | Max Weekly Payout | Coverage Hours/Week |
|---|---|---|---|
| Silver | ₹35 | ₹800 | Up to 10 hours |
| Gold | ₹65 | ₹1,500 | Up to 16 hours |
| Platinum | ₹110 | ₹2,500 | Up to 24 hours |

### AI-Adjusted Pricing

Our ML model adjusts the base premium weekly based on:
- **Zone risk score** — historical flood/rain data for the worker's delivery zone
- **Season** — monsoon weeks carry higher risk, priced accordingly
- **Claim history** — workers with clean history get a 5–10% loyalty discount
- **Weather forecast** — if next week looks clear, premium drops slightly

> Example: Rajan operates in Koramangala, Bengaluru — a zone historically prone to waterlogging. His Gold premium is ₹72/week during monsoon months vs. ₹58/week in summer.

---

## ⚡ Parametric Triggers

No human adjuster. No paperwork. These are our **5 automated triggers**:

| # | Trigger | Data Source | Threshold | Auto-Claim? |
|---|---|---|---|---|
| 1 | Heavy Rain | OpenWeatherMap API | > 35mm / 3 hours in worker's pincode | ✅ Yes |
| 2 | Extreme Heat | OpenWeatherMap API | > 43°C sustained for 4 hours | ✅ Yes |
| 3 | Severe AQI | CPCB / IQAir API | AQI > 300 for 3+ hours | ✅ Yes |
| 4 | Zone Curfew | Government alert API / manual | Official closure notification | ✅ Yes |
| 5 | Platform Outage | Swiggy/Zomato API ping (mocked) | API down > 2 hours | ✅ Yes |

When a trigger fires, GigShield:
1. Cross-validates the event against 2+ data sources
2. Checks worker's active GPS location within the affected zone
3. Initiates claim automatically — worker gets a push notification
4. Processes payout within 2 hours to UPI

---

## 🤖 AI/ML Integration Plan

### 1. Dynamic Premium Calculation (Phase 1–2)
- **Model:** Gradient Boosted Trees (XGBoost)
- **Features:** Zone, season, historical disruption frequency, worker tenure, claim history, 7-day weather forecast
- **Output:** Weekly premium multiplier (0.85x – 1.4x of base rate)

### 2. Fraud Detection (Phase 2–3)
- **GPS Spoofing Detection:** Compare claimed location vs. platform GPS logs (mocked)
- **Anomaly Detection:** Flag claims where disruption data doesn't match worker's logged zone
- **Duplicate Prevention:** One active claim per disruption event per worker
- **Behavioral Scoring:** Workers who always claim at trigger threshold are flagged for review

### 3. Risk Profiling on Onboarding
- Worker answers 5 questions (city, zone, platform, avg working hours, experience)
- AI assigns an initial risk score and recommends a tier
- Score refines over time with actual claim and earnings data

---

## 🖥️ Platform Choice: Mobile Web (PWA)

**We chose a Progressive Web App (PWA)** over a native app for these reasons:

- Delivery partners use low-end Android phones with limited storage
- No app store download friction — share a link, open in Chrome, done
- Works offline for basic features (view coverage, check payout status)
- Can be embedded inside Swiggy/Zomato partner apps later via WebView

---

## 🏗️ Tech Stack

| Layer | Technology | Reason |
|---|---|---|
| Frontend | React + Tailwind CSS (PWA) | Fast, mobile-responsive, offline-capable |
| Backend | FastAPI (Python) | Lightweight, async, great for ML integration |
| Database | PostgreSQL | Relational — policies, claims, payouts, workers |
| ML/AI | scikit-learn / XGBoost | Premium calculation + fraud scoring |
| Auth | JWT + OTP (phone number) | Frictionless for gig workers |
| Weather API | OpenWeatherMap (free tier) | Real-time + forecast data |
| AQI API | IQAir / CPCB (free tier) | Pollution monitoring |
| Payments | Razorpay Test Mode | UPI payout simulation |
| CI/CD | GitHub Actions | Automated testing + deployment |
| Containerization | Docker + Docker Compose | Consistent environments |
| Hosting | Render / Railway (free tier) | Zero-cost demo deployment |

---

## 🗄️ Database Schema (High-Level)

```
workers          → id, name, phone, city, zone, platform, tier, risk_score, created_at
policies         → id, worker_id, tier, premium_amount, coverage_start, coverage_end, status
triggers         → id, type, zone, severity, data_source, triggered_at, verified
claims           → id, worker_id, policy_id, trigger_id, amount, status, initiated_at
payouts          → id, claim_id, worker_id, amount, upi_id, processed_at, status
fraud_flags      → id, claim_id, reason, score, flagged_at, reviewed
```

---

## 📅 Development Plan (6 Weeks)

### Phase 1 — Seed (Weeks 1–2): Ideation & Foundation ✅
- [x] Define persona (Zomato/Swiggy food delivery)
- [x] Design weekly premium model and trigger logic
- [x] Define tech stack and architecture
- [x] Set up GitHub repo and project structure
- [ ] Build basic worker onboarding flow (UI mockup)
- [ ] Scaffold FastAPI backend with DB schema

### Phase 2 — Scale (Weeks 3–4): Core Platform
- [ ] Worker registration + OTP login (mobile)
- [ ] Policy creation with AI-calculated weekly premium
- [ ] Connect OpenWeatherMap + IQAir APIs
- [ ] Build 5 parametric trigger monitors (cron jobs)
- [ ] Auto-claim initiation on trigger fire
- [ ] Claims management dashboard (worker view)
- [ ] Razorpay test mode payout simulation

### Phase 3 — Soar (Weeks 5–6): Intelligence & Polish
- [ ] GPS spoofing fraud detection
- [ ] Historical data anomaly scoring
- [ ] Dual dashboard: Worker view + Admin/Insurer view
- [ ] Predictive analytics for upcoming week's risk
- [ ] Final demo video + pitch deck

---

## 👥 Team Roles — Survey Corps (5 Members)

| Member | Role | Responsibility |
|---|---|---|
| Member 1 | Team Lead + Backend | FastAPI, DB design, trigger engine |
| Member 2 | ML Engineer | Premium model, fraud detection |
| Member 3 | Frontend Developer | React PWA, worker onboarding UI |
| Member 4 | DevOps + Integration | GitHub Actions, Docker, API integrations |
| Member 5 | Product + QA | User flows, testing, pitch deck, demo video |

---

## 🚀 Why GigShield Will Win

- **Hyper-specific persona** — every design decision is made for Rajan, not a generic gig worker
- **True parametric** — zero-touch claims, no adjuster, no delay
- **Financially viable** — ₹35–110/week is psychologically affordable; the platform deduction model removes payment friction entirely
- **AI-first** — not a rule engine with "AI" in the name; genuine ML driving pricing and fraud
- **Scalable** — same architecture extends to Amazon/Flipkart and Zepto/Blinkit personas with persona config changes

---

## 🛡️ Adversarial Defense & Anti-Spoofing Strategy

> **Market Crash Response:** A syndicate of 500 workers used GPS-spoofing apps to fake locations inside red-alert weather zones, triggering mass false payouts. Simple GPS verification is obsolete. Here is GigShield's layered defense architecture.

---

### 1. The Differentiation — How We Tell Real from Fake

A genuine stranded worker and a GPS spoofer look identical on a map coordinate alone. Our ML model looks at **behavioral coherence** — does everything else about this worker's session make sense given their claimed location?

**The Genuine Worker Profile:**
- Was actively receiving and completing orders in that zone *before* the disruption hit
- Their device's accelerometer and battery data show outdoor movement patterns (vibration, GPS signal strength fluctuating as expected on a moving bike)
- Network signal shows cell tower IDs consistent with the claimed pincode — not a VPN or mocked location
- Their order history on the platform shows deliveries in that zone over the past weeks

**The Spoofer Profile:**
- GPS coordinates are suspiciously static — a real worker in a storm moves around; a spoofer sits at one point
- Device shows WiFi-connected (home network) while claiming to be in a flooded outdoor zone
- No platform order activity in the hours before the trigger — they logged off, then "appeared" in the zone exactly when the alert fired
- Cell tower data does not match the claimed GPS pincode
- Multiple claim initiations within seconds of the trigger firing — coordinated ring behavior

Our **Coherence Score** (0–100) is computed per claim by combining all these signals. Claims below a threshold (e.g., score < 55) are automatically flagged for the secondary review tier rather than instant payout.

---

### 2. The Data — Beyond GPS Coordinates

These are the specific data points our system collects and cross-references for every claim:

| Data Point | Source | What It Detects |
|---|---|---|
| **Cell tower triangulation** | Device network metadata | VPN/mock GPS that doesn't match real cell tower location |
| **Device accelerometer patterns** | Mobile sensor API | Static device pretending to be outdoors on a bike |
| **WiFi network status** | Device connectivity | Home WiFi active = not outdoors in a storm |
| **Platform order activity log** | Swiggy/Zomato API (mocked) | Was the worker actually working before the trigger? |
| **GPS coordinate velocity** | Consecutive GPS pings | Real workers move; spoofers stay static or teleport |
| **GPS signal strength variance** | Device telemetry | Urban outdoor signal fluctuates; spoofed signal is unnaturally clean |
| **Claim timing vs. trigger timing** | System timestamp | Coordinated rings claim within seconds of trigger; genuine workers take minutes |
| **Historical zone presence** | Our own DB | Has this worker ever delivered in this zone before? |
| **Peer claim density** | Our own DB | Sudden spike of 20+ claims from same pincode = ring alert |
| **Device fingerprint** | App session metadata | Same physical device filing claims under multiple worker IDs |

**Coordinated Ring Detection — The Cluster Algorithm:**

When more than **N claims arrive from the same pincode within a 10-minute window**, our system automatically:
1. Raises the Coherence Score threshold for that zone temporarily
2. Cross-checks whether the claimants have any social graph overlap (same referral chain, same onboarding date batch)
3. Triggers a manual review queue for the entire cluster rather than instant payout
4. Alerts the admin dashboard with a ring-fraud probability score

---

### 3. The UX Balance — Flagged Claims Without Punishing Honest Workers

This is the hardest design problem. A genuine worker in a storm may have patchy GPS, low battery, and no active orders (because the platform itself paused deliveries during the alert). We cannot penalize them for looking like a spoofer.

**Our Three-Tier Claim Resolution Flow:**

```
Trigger Fires
      │
      ▼
┌─────────────────────────────┐
│   Coherence Score computed  │
└─────────────┬───────────────┘
              │
    ┌─────────┼──────────┐
    ▼         ▼          ▼
Score ≥ 75  55–74     Score < 55
    │         │          │
    ▼         ▼          ▼
INSTANT    SOFT       HOLD &
PAYOUT    VERIFY     REVIEW
(< 2 hrs)  (self)    (manual)
```

**Tier 1 — Instant Payout (Score ≥ 75):**
Worker receives UPI payout within 2 hours. No friction. This covers the vast majority of legitimate claims.

**Tier 2 — Soft Verification (Score 55–74):**
Worker gets a push notification: *"We're verifying your claim — tap to confirm your location with one photo."* They take a single photo (rain, street, surroundings). Our vision model does a basic sanity check (is there water? is it outdoors?). If confirmed, payout releases within 4 hours. No human involved.

- Workers in known low-connectivity zones (flagged in our DB) skip the photo step and get a 30-minute grace period before auto-approval
- First-time flagged workers get benefit of the doubt on their first claim — no denial, just a note on their profile

**Tier 3 — Hold & Review (Score < 55):**
Claim is held. Worker is notified: *"Your claim is under a quick security review. You'll hear from us within 24 hours."* A human admin reviews the cluster data. If cleared, payout is released with a ₹50 inconvenience credit added. If confirmed fraud, the claim is denied and the worker's account is flagged.

**What We Never Do:**
- We never auto-deny a claim based on score alone without human review at Tier 3
- We never share why a worker was flagged publicly (prevents gaming the system)
- We never penalize a worker's future premiums for a single flagged claim that was later cleared

---

### Anti-Spoofing Architecture Summary

```
[Claim Initiated]
       │
       ▼
[Multi-Signal Collector]
  ├── GPS + Cell Tower Delta
  ├── Device Sensor Fingerprint  
  ├── Platform Activity Check
  ├── Claim Cluster Analyzer
  └── Historical Zone Validator
       │
       ▼
[Coherence Scoring Model]  ← Trained on synthetic fraud + genuine claim datasets
       │
       ▼
[Three-Tier Resolution Engine]
  ├── Instant Payout
  ├── Soft Verify (photo + low-connectivity bypass)
  └── Human Review Queue
       │
       ▼
[Feedback Loop] ← Confirmed fraud cases retrain the scoring model weekly
```

The syndicate organized on Telegram. We monitor claim timing correlation, not Telegram. Our system doesn't need to find the group — it finds the pattern. And every confirmed fraud case makes the model smarter for next week.

---

*Survey Corps — We go beyond the walls so gig workers don't have to face the risk alone.*
