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

*Survey Corps — We go beyond the walls so gig workers don't have to face the risk alone.*
