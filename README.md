# gigshield-ai-devtrails
# GigShield AI
### AI-Powered Parametric Income Protection for Delivery Partners
Guidewire DevTrails 2026

---

## Problem Statement

India’s gig economy delivery partners working with platforms like Zomato and Swiggy rely on daily earnings. External disruptions such as heavy rain, extreme heat, pollution, or sudden curfews can significantly reduce their working hours.

These disruptions can cause delivery partners to lose 20–30% of their weekly income. Currently, gig workers do not have any insurance coverage that protects them from such income loss.

---

## Proposed Solution

GigShield AI is an AI-powered parametric insurance platform designed to protect delivery partners from income loss caused by environmental and social disruptions.

The platform automatically monitors external conditions such as weather and pollution. When predefined thresholds are exceeded, the system automatically triggers a claim and provides instant payouts to delivery partners.

The insurance model is designed with a **weekly premium structure** that aligns with the earnings cycle of gig workers.

---

## Target Persona

Food Delivery Partners working with platforms such as:

- Zomato
- Swiggy

Typical profile:

- Daily earnings: ₹500 – ₹1200
- Deliveries per day: 15 – 25
- Work dependent on weather and city conditions

---

## Weekly Premium Model

| Risk Level | Weekly Premium | Coverage |
|-------------|---------------|----------|
| Low Risk | ₹20 | ₹400 |
| Medium Risk | ₹35 | ₹600 |
| High Risk | ₹50 | ₹800 |

The premium is calculated using AI based on:

- Historical weather patterns
- Location risk
- Delivery activity trends

---

## Parametric Triggers

Claims are automatically triggered based on predefined environmental conditions.

| Event | Threshold |
|------|-----------|
| Heavy Rain | Rainfall > 50mm |
| Extreme Heat | Temperature > 42°C |
| Severe Pollution | AQI > 400 |
| Flood Alert | Government disaster notification |

If these conditions are met and delivery activity drops significantly, the system automatically processes a claim.

---

## AI/ML Integration

### Risk Assessment Model

AI predicts the probability of disruptions using historical environmental data and delivery patterns. Based on this prediction, the system dynamically calculates weekly premiums.

Possible ML models:
- Logistic Regression
- Random Forest

### Fraud Detection

AI-based anomaly detection is used to prevent fraudulent claims by analyzing:

- Location inconsistencies
- Duplicate claims
- Unusual delivery inactivity

---

## Workflow

1. Delivery partner registers on the mobile application.
2. AI generates a risk profile based on location and environmental data.
3. A weekly insurance policy is created.
4. External APIs continuously monitor environmental conditions.
5. If a parametric trigger occurs, a claim is automatically generated.
6. Fraud detection validates the claim.
7. Instant payout is processed.

---

## Integration APIs

- Weather API
- Pollution API
- Payment gateway (UPI simulation)
- Delivery platform activity API (mock)

---

## Technology Stack

Frontend  
React Native

Backend  
Node.js / Spring Boot

AI/ML  
Python (Scikit-learn)

Database  
PostgreSQL

Cloud  
AWS / Guidewire Cloud

---

## Analytics Dashboard

The platform provides an analytics dashboard displaying:

- Active policies
- Trigger events
- Claims processed
- Fraud alerts
- Weekly payouts

---

## Development Plan

Week 1-2  
Research, architecture design, and prototype development.

Week 3-4  
Implementation of policy creation and parametric triggers.

Week 5-6  
Integration of fraud detection, payout simulation, and analytics dashboard.

---

## Future Enhancements

- Real-time delivery platform integration
- Personalized insurance pricing
- Advanced predictive disruption modeling
