# 📦 Brownbox

> **AI-powered courier estimation + packing transparency platform for MSMEs and courier companies.**

Brownbox replaces slow, manual courier quoting with instant AI-driven weight estimation from parcel images, while building customer trust through structured packing proof — all accessible from a single customer dashboard.

---

## 🚀 What is Brownbox?

Brownbox is a two-sided courier-tech SaaS that solves two tightly linked problems in MSME shipping:

1. **Slow, manual courier cost estimation** — MSMEs currently rely on calls, WhatsApp messages, and physical visits just to get a quote. Brownbox reduces this to minutes via photo upload + AI weight estimation.

2. **Lack of packing transparency** — Customers have no visibility into how their parcels are handled, leading to disputes and trust issues. Brownbox enforces proof capture (photos + videos) and delivers it directly to customers.

---

## 🎯 Target Users

| User | Role | What They Get |
|------|------|---------------|
| **MSME Shipper** | B2B2C end customer | Instant AI quote, packing proof, invoice, tracking — all in one dashboard |
| **Courier Ops Executive** | Internal user | Structured workflow, enforced proof upload, communication logs |
| **Courier Owner/Admin** | B2B paying customer | Scalable CRM, configurable pricing, dispute reduction, analytics |

---

## ✨ Core Features

### 🧠 Public AI Price Estimator
- Google login + phone OTP verification
- Upload 1–5 parcel images
- Salesforce Vision / OpenAI Vision analyzes images and returns:
  - Estimated weight (grams/kg)
  - Object description + reasoning text
  - Confidence label (High / Medium / Low)
  - Disclaimer text
- Rule-based pricing engine (direct weight or volumetric — configurable)
- Quote options: Economy / Standard / Express
- Declared weight fallback for low-confidence estimates
- Email delivery with Customer Dashboard link

### 🗂️ Customer Dashboard (Portal)
- Accessible via secure email link
- "My Bookings" history across all shipments
- Per-booking view:
  - AI estimate summary + explanation
  - Packing proof (photos + videos)
  - Invoice download
  - Tracking ID + tracking link
  - Booking status timeline

### 🏢 Courier CRM + Billing
- **Dashboard** — KPI cards, alerts (proof pending, email failures, low-confidence estimates)
- **Bookings** — Status-driven workflow with filters (proof pending, low confidence, date range)
- **Booking Detail** — Customer info, AI output, pricing breakdown, communication log, resend actions
- **Packing Transparency Module** — Enforced minimum upload: ≥3 photos + ≥2 videos before status progression
- **Billing** — Invoice PDF generation + tracking ID creation
- **Settings** — Pricing mode, proof requirements, email configuration, AI controls, demo mode

---

## 🏗️ Architecture

```
Vendor UI (Lovable)
        │
        ▼
  n8n Webhook Trigger
        │
        ▼
 OpenAI / Salesforce Vision API  ──►  AI Weight Estimation
        │
        ▼
   Pricing Engine (Rule-based)
        │
        ▼
    CRM Database (Supabase)
        │
   ┌────┴────┐
   ▼         ▼
Gmail API   Twilio WhatsApp API (Phase 2)
   │
   ▼
Customer Portal (Dashboard)
```

**Stack:**

| Layer | Technology |
|-------|-----------|
| Frontend / UI | Lovable (no-code, desktop) |
| Automation / Orchestration | n8n |
| AI / Vision | OpenAI Vision API / Salesforce Vision |
| Database | Supabase |
| Email | Gmail API |
| WhatsApp (Phase 2) | Twilio API |
| Media Storage | AWS S3 / Cloudinary |
| Auth | Google OAuth + Phone OTP |

---

## 📐 AI Usage

Brownbox uses **Agentic AI** in a controlled, limited scope:

```
Vendor uploads images
        │
        ▼
  n8n Webhook triggered
        │
        ▼
  OpenAI Vision API called
        │
        ▼
  Returns: weight estimate + description + reasoning + confidence
        │
        ▼
  Pricing Engine applies courier rules
        │
        ▼
  Result stored in CRM + sent to customer
```

> ⚠️ **Important constraint:** AI does not set prices. Pricing is always rule-based and configured by the courier company. All quotes display: *"Estimated price — final price confirmed after pickup."*

**AI Failure Handling:**
- Low confidence → Declared weight fallback prompt shown
- Poor image quality → Vendor asked to re-upload
- API downtime → n8n logs failure + sends cached fallback (Demo Mode)
- All failures logged with retry mechanism

---

## 📊 Success Metrics

### Phase 1 (Demo)
- End-to-end demo run success rate: **≥ 90%**
- AI estimate success rate: **≥ 85–90%**
- Email send success rate: **≥ 95%**
- Quote generated in: **< 60 seconds**

### Phase 2 (Pilot)
- Quote time reduction: **≥ 80%**
- Packing proof compliance: **≥ 95%**
- Packing-related dispute reduction: **≥ 50%**
- Customer satisfaction (transparency): **≥ 4.0 / 5.0**
- Portal open rate: **≥ 60%**
- WhatsApp delivery success: **≥ 90–95%**

---

## 🗺️ Phasing

### Phase 1 — Investor Demo *(Current)*
- ✅ Public AI Estimator (desktop)
- ✅ Customer Dashboard / Portal
- ✅ Courier CRM (Dashboard / Bookings / Settings)
- ✅ Packing Transparency Module (min 3 photos + 2 videos enforced)
- ✅ Invoice + Tracking generation
- ✅ Email communications with portal link
- ✅ Demo Mode (cached responses, seed data)

### Phase 2 — Post-Demo / Pilots
- 🔜 WhatsApp notifications (Twilio)
- 🔜 Optional GenAI packaging suggestions
- 🔜 Agentic decision support (ops-side assistive)
- 🔜 Mobile support
- 🔜 Advanced role-based access control

---

## 🚧 Out of Scope (Phase 1)

- ❌ WhatsApp messaging (Phase 2)
- ❌ Mobile app
- ❌ In-platform pickup booking (external links only — Porter, etc.)
- ❌ AI-driven pricing or auto-negotiation
- ❌ Real-time carrier tracking API integrations
- ❌ Multi-branch enterprise admin
- ❌ Integrated payments
- ❌ Automated packing quality scoring

---

## 🔐 Packing Proof Requirements

The transparency module enforces the following before a booking can progress:

| Media Type | Minimum | Maximum |
|-----------|---------|---------|
| Photos | 3 | 20 |
| Videos | 2 | 10 |

Submit button is **disabled** until minimums are met. Upload timestamps and uploader identity are recorded for audit.

---

## 👥 Team

| Member | Primary Role |
|--------|-------------|
| Avinash | Product, Architecture, Coordination |
| Yash | UX — Estimator, Portal, CRM |
| Chaithanya | Backend, Salesforce Vision Integration |
| Prabhanjan | n8n Workflows, Pricing Engine, Backend |
| Niraj | QA, Demo Reliability |

---

## 💡 Value Proposition

> *"Brownbox gives MSMEs instant courier quotes from parcel photos and builds trust with packing proof, invoices, and tracking — all in one customer dashboard."*

**For MSME shippers:** No more calls. No more waiting. No more surprises.

**For courier companies:** Scale volume without scaling staff. Reduce disputes with evidence. Look professional.

---

## 📄 License

This project is proprietary. All rights reserved © Brownbox.

---

*Built for the courier-tech space. Designed for trust.*
