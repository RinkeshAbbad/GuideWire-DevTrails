# 🚀 VIPE – Verified Income Protection Engine

## 📌 Overview

**VIPE (Verified Income Protection Engine)** is an AI-powered **parametric insurance platform enhanced with intelligent verification** designed to protect gig workers from **verified income loss caused by external disruptions** such as extreme weather, pollution, and mobility restrictions.

Unlike traditional insurance systems, VIPE ensures **accurate, fraud-resistant, and instant payouts** using a **Multi-Source Truth Engine + AI Decision Layer**.

---

## 📌 What is Parametric Insurance?

VIPE follows a **parametric insurance model**, where payouts are automatically triggered based on predefined real-world parameters (e.g., rainfall, AQI, traffic disruption), instead of manual claim verification.

### ✅ Benefits:

* Instant payouts
* No paperwork
* Transparent rules
* Fully automated system

---

## 👤 Target Persona

**Name:** Rahul
**Age:** 26
**City:** Mumbai
**Profession:** Swiggy Delivery Partner
**Daily Income:** ₹800–₹1000

### ⚠️ Pain Points:

* Loses ₹300–₹500 during disruptions
* No compensation for forced inactivity
* Cannot afford complex insurance
* Needs instant payouts

### 💡 Insight:

Rahul needs **real-time, automated income protection**, not traditional insurance.

---

## ❗ Problem Statement

Gig workers lose **20–30% of their income** due to:

* Heavy rainfall and flooding
* Extreme heat and pollution
* Curfews and local disruptions

### ❌ Existing Systems Fail Because:

* No income-loss coverage
* Manual claim processes
* High fraud risk in automation

---

## 💡 Solution

VIPE introduces a **Verified Claim Engine** that ensures payouts only when:

* External disruption is real
* Worker activity is impacted
* Income loss is measurable

---

## 🔥 Key Innovation: Multi-Source Truth Engine

Instead of relying on a single trigger, VIPE validates claims using **three independent signals**:

---

### 🌧️ 1. Environmental Signal

* Rainfall, AQI, temperature
* Indicates potential disruption

**Threshold:**

* Rainfall > 50mm

**APIs:** OpenWeather, AQI APIs

---

### 🚦 2. Mobility Signal

Traffic Index (0–1 scale):

* 1.0 → Normal traffic
* 0.0 → Full disruption

**Threshold:**

* Traffic Index < 0.4

**APIs:** Mapbox / Google Maps
Traffic data is normalized into a 0–1 Traffic Index based on congestion levels provided by the API.

---

### 📉 3. Worker Activity Signal

* Delivery activity drop
* Validates real inability to work

---

## ⚠️ Why Single-Trigger Systems Fail

Traditional systems rely only on weather (e.g., rainfall), which:

* Does not always indicate income loss
* Can be easily exploited

### ✅ VIPE Approach:

* Environmental + Mobility + Activity validation
* Ensures **accurate and fair payouts only when loss is real**

---

## 🛡️ Verified Claim Engine

### 🔹 Step 1: Rule-Based Validation

* Rainfall > 50mm
* Traffic Index < 0.4
* Activity Drop > 40%
* Income Loss > ₹300

If any condition fails → ❌ Rejected

---

### 🔹 Step 2: AI Risk Score

```
risk_score = f(rainfall, AQI, traffic, time_of_day)
```

* Output range: 0–1

---

### 🔹 Step 3: Confidence Score

```
confidence = (0.4 × weather) + (0.3 × traffic) + (0.3 × activity)
Weights are assigned based on relative reliability of signals, with environmental data having the highest impact.
```

---

### ✅ Final Decision Logic

IF:

* Rule conditions = TRUE
* risk_score > 0.6
* confidence > 0.65

→ ✅ Claim Approved
→ Instant payout triggered

ELSE → ❌ Rejected

---

## 🤖 AI/ML Strategy

### 🔹 Risk Prediction Model

**Inputs:**

* Rainfall
* AQI
* Traffic index
* Time of day

**Model:**

* Lightweight regression model trained on simulated disruption data

**Output:**

* Risk Score (0–1)

---

## ⚡ System Reliability

- API fallback using simulated data
- Graceful degradation in case of API failure
- Cached responses for faster processing

## 🧪 Implementation Status

- Backend APIs: Implemented (Spring Boot)
- AI Service: Risk scoring model implemented
- External APIs: Integrated with fallback
- Claim Engine: Fully functional

## 🔒 Fraud Prevention System

* Multi-signal validation
* GPS-based location verification
* Time correlation checks
* Maximum 2 claims/week
* Behavioral anomaly detection

---

## 💰 Dynamic Weekly Pricing Model

Premium is calculated using AI-based risk:

```
premium = base_price + (risk_score × multiplier)
```

### 📊 Plans:

| Plan     | Price Range | Coverage |
| -------- | ----------- | -------- |
| Basic    | ₹30/week    | ₹500     |
| Standard | ₹50/week    | ₹800     |
| Premium  | ₹80/week    | ₹1200    |

---

## ⚙️ System Workflow

1. User registers and selects plan
2. System calculates risk score
3. Weekly premium assigned
4. Real-time APIs monitored
5. Disruption detected
6. Verified Claim Engine executes
7. Fraud check performed
8. Instant payout triggered

---

## 📌 Example Scenario

Rahul is working in Mumbai:

* Rainfall = 70mm ✅
* Traffic Index = 0.3 ✅
* Activity Drop = 60% ✅

System Output:

* Risk Score = 0.75
* Confidence = 0.7

→ ✅ Claim Approved
→ ₹500 credited instantly

---

## 🏗️ System Architecture

### 🔹 Frontend

* React.js

### 🔹 Backend

* Java (Spring Boot)
* REST APIs
* JWT Authentication

### 🔹 AI Service

* Python (FastAPI)
* Scikit-learn

### 🔹 Database

* MySQL / PostgreSQL

### 🔹 External APIs

* OpenWeather API
* AQI API
* Mapbox / Google Traffic

---

## 🔗 Microservices Communication

* Spring Boot ↔ AI Service via REST
* Endpoint: `/predict` → returns risk score

---

## 🖥️ User Flow

1. User registers
2. Selects weekly plan
3. Dashboard displays coverage
4. System monitors conditions
5. Claim triggered automatically
6. User receives payout notification

---

## 📊 Dashboard

### 👤 Worker Dashboard

* Active coverage
* Weekly premium
* Earnings protected

### 🛠️ Admin Dashboard

* Risk heatmaps
* Fraud alerts
* Claim analytics
* Weekly payout reports

---

## 📦 MVP Scope

* Authentication system
* Weekly plan selection
* API integrations (Weather, AQI, Traffic)
* Risk scoring model
* Verified claim engine
* Dashboard

---

## 🚀 Scalability & Future Scope

* Expand to Uber/Ola drivers
* Support multiple cities
* Platform integrations (Swiggy, Zomato APIs)
* Advanced ML models
* Voice support (regional languages)

---

## 🎯 Impact

* Reduces financial instability for gig workers
* Ensures fair, fraud-proof payouts
* Scalable real-world solution

---

## 🏆 Why VIPE Stands Out

* Multi-source claim validation
* Hybrid AI + rule-based decision engine
* Real-time API integration
* Strong fraud prevention system
* Business-viable weekly model

---

## 🔗 Repository

https://github.com/RinkeshAbbad/GuideWire-DevTrails

---

## 🧑‍💻 Team

**Team InnovateX**

---

## 📌 Conclusion

VIPE redefines gig worker protection by combining **AI, real-time data, and intelligent validation**, ensuring payouts are **accurate, instant, and justified**.

---
