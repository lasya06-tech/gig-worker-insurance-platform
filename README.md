# AI-Powered Parametric Insurance for Gig Workers

## Overview
India’s gig economy relies heavily on food delivery partners working with platforms such as Swiggy and Zomato. These workers are highly vulnerable to income loss caused by external and uncontrollable factors such as extreme weather conditions, hazardous air quality, and city-level restrictions.

This project proposes an AI-powered parametric insurance platform that provides automated weekly income protection. The system monitors real-world conditions and triggers payouts automatically when disruptions occur.

---

## Target Persona: Food Delivery Partner

This solution is specifically designed for food delivery partners to ensure focused risk modeling and accurate disruption detection.

### Profile
- Daily earnings: 400 to 800 rupees  
- Weekly earning cycle  
- Outdoor, condition-dependent work  

### Problem Scenario
When heavy rainfall or hazardous air quality occurs:
- Delivery activity drops significantly  
- Workers lose up to 30 percent of income  
- No existing system compensates this loss  

---

## Proposed Solution

A parametric insurance platform where claims are triggered automatically based on predefined external conditions.

### Key Capabilities
- Real-time monitoring of environmental data  
- AI-based risk assessment  
- Automatic claim triggering  
- Instant payout processing  

---

## Weekly Premium Model

The system uses a weekly pricing model aligned with gig workers’ earning patterns.

### Pricing Factors
- Location risk  
- Weather history  
- Air quality trends  
- Area disruption frequency  

Premiums are dynamically adjusted:
- Low-risk areas → lower premium  
- High-risk areas → higher premium  

---

## Trust-Based Eligibility & Subsidized Coverage System(Our Value-Added Features)

- The platform follows a weekly premium model for all workers

- A Trust Score is assigned based on:
  - Activity consistency
  - Past claims
  - Location reliability

- Claim eligibility depends on minimum activity history to prevent short-term misuse

- The donation pool subsidizes premiums for:
  - Low-income workers
  - High-risk zones

- Trust Score impacts system behavior:
  - High Trust Score → lower premiums and faster payouts
  - Low Trust Score → stricter validation and delayed eligibility

- AI detects abnormal behavior such as:
  - Join-and-claim patterns
  - Unusual claim frequency
  - Location inconsistencies

- Ensures:
  - Fair pricing for all users
  - No randomness or timing-based advantage
  - Prevention of misuse
  - Support for genuine workers

---

## Parametric Triggers

The system uses predefined thresholds to detect disruptions and trigger claims automatically.

### Rainfall Trigger
- Rainfall exceeds 10 mm per hour  
- Or continuous heavy rain for more than 2 hours  

### Air Quality Trigger
- AQI exceeds 300  

### Mobility Restriction Trigger
- Curfews or government restrictions  

### Platform Disruption Trigger
- Order volume drops below 30 percent of average  
- Platform outages  

These triggers are verified using APIs or simulated data, ensuring accurate and automated claim processing.

---

## AI and Machine Learning Integration

### Risk Scoring Engine
Inputs:
- Geolocation  
- Weather history  
- Pollution trends  

Output:
- Risk level (Low, Medium, High)  

Purpose:
- Enables fair premium calculation  

---

### Dynamic Premium Calculation
- Adjusts pricing weekly based on risk  
- Ensures fairness and sustainability  

---

### Fraud Detection System

Detects:
- Fake claims  
- GPS spoofing  
- Duplicate claims  

Methods:
- Anomaly detection  
- Location consistency checks  
- Activity validation  

Purpose:
- Prevent misuse and maintain system trust  

---

## System Workflow

1. User registers as a food delivery partner  
2. System calculates risk score  
3. Weekly premium is generated  
4. User activates coverage  
5. System monitors conditions  
6. Trigger detected  
7. Claim auto-generated  
8. Fraud validation  
9. Instant payout  

---

## Technology Stack

Frontend:
- React / HTML / CSS / JavaScript  

Backend:
- Node.js / Express  

Database:
- MongoDB / Firebase  

AI/ML:
- Python / Scikit-learn  

APIs:
- Weather API  
- AQI API  
- Mock disruption data  

Payments:
- Razorpay (Test Mode) / Stripe  

---

## Key Features

- AI-driven risk scoring  
- Weekly dynamic pricing  
- Automated claims  
- Fraud detection  
- Donation-based coverage  

---

## Vision

To build a system where gig workers do not suffer financial loss due to factors beyond their control.