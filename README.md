# ScamPulse 🛡️
### Pause. Check. Protect yourself.

[![Live Demo](https://img.shields.io/badge/🚀_Try_ScamPulse-Live_Demo-20C997?style=for-the-badge)](https://skid-bright-18483637.figma.site)

**🌐 Live Application:** https://skid-bright-18483637.figma.site

**💻 GitHub Repository:** https://github.com/sameekshasingh-exe/ScamPulse

**🏆 Hackathon:** HackRush 2026 — AI/ML Track

**👥 Team:** ByteForce

---

## 🚀 Try ScamPulse Live

Experience the ScamPulse prototype directly in your browser:

### [👉 OPEN SCAMPULSE — LIVE DEMO](https://skid-bright-18483637.figma.site)

No installation required.

---

## 📌 About ScamPulse

ScamPulse is an explainable scam-risk detection web application designed to help Indian digital-payment users recognise suspicious messages, links, phone numbers and emails before taking action.

It analyses common scam patterns, explains the warning signals it detects, and recommends practical safety steps.

## 🚨 Problem Statement

Digital scams increasingly exploit human trust rather than technical vulnerabilities.

Fraudsters use impersonation, urgency, fake refunds, phishing links, job offers and requests for confidential information to manipulate users into taking unsafe actions.

Users need a simple way to recognise suspicious communication before clicking links, sharing information or making payments.

## 💡 Our Solution

ScamPulse provides a single platform where users can examine suspicious communication, understand potential warning signals and learn how to respond safely.

**Our guiding principle: Recognise the pattern. Not just the message.**

## ✨ Key Features

### 1. Scam Checker
- Check suspicious messages, URLs, phone numbers and email addresses.
- Identify common scam-related text patterns.
- Display risk classifications and matched warning signals.
- Provide practical next-step recommendations.

### 2. Scam Report Feed
- Browse illustrative scam reports.
- Search by keywords and locations.
- Filter reports by category.
- Sort reports by recency and report count.

### 3. Report a Scam
- Submit suspicious incidents through a guided form.
- Select scam categories.
- Describe suspicious communication.
- Provide relevant contact and regional information.

### 4. Trends Dashboard
- Explore scam categories.
- View available report statistics.
- Examine trends represented in the prototype dataset.

### 5. Learn and Stay Protected
- OTP safety awareness.
- Phishing awareness.
- Fake refund scam prevention.
- Delivery scam awareness.
- Financial safety recommendations.

### 6. Responsive Interface
- Mobile-friendly layouts.
- Reusable UI components.
- Simple navigation.
- Consistent application design.

## ⚙️ How It Works

ScamPulse currently uses a deterministic, rule-based detection engine.

1. **User Input:** The user enters a suspicious message, URL, phone number or email.
2. **Input Analysis:** The application processes the input locally.
3. **Signal Detection:** Predefined patterns identify urgency, impersonation, OTP requests, payment pressure and other indicators.
4. **Risk Classification:** Detected signals contribute to a heuristic risk assessment.
5. **Recommended Action:** The application explains the findings and provides relevant precautions.

**Note:** The results are guidance, not verified fraud determinations. A message without matching patterns is not necessarily legitimate.

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| React 19 | Frontend |
| TypeScript | Type safety |
| Vite 8 | Development and build |
| React Router | Navigation |
| Tailwind CSS 4 | Styling |
| Custom CSS | Application styling |
| Browser localStorage | Local report persistence |
| Figma Make | Prototype development and hosting |
| pnpm | Package management |

## 🏗️ Project Architecture

```text
             USER
               |
               v
        React Frontend
               |
               v
         Scam Checker
               |
               v
      Input Normalisation
               |
               v
      Pattern-Based Engine
               |
               v
      Risk Classification
               |
               v
     Signals and Precautions


       REPORT MANAGEMENT
               |
               v
          reportStore
               |
               v
          localStorage
               |
               v
        Feed and Trends
```

The current prototype is browser-based. It does not currently use a production backend, trained machine-learning model or live external threat-intelligence provider.

## 📁 Project Structure

```text
ScamPulse/
├── public/
├── src/
│   ├── components/
│   │   └── ui.tsx
│   ├── services/
│   │   └── scamData.ts
│   ├── App.tsx
│   ├── routes.tsx
│   ├── types.ts
│   ├── index.css
│   └── main.tsx
├── package.json
├── pnpm-lock.yaml
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js 22
- pnpm 10

### 1. Clone the repository

```bash
git clone https://github.com/sameekshasingh-exe/ScamPulse.git
```

### 2. Navigate to the project

```bash
cd ScamPulse
```

### 3. Install dependencies

```bash
pnpm install --frozen-lockfile
```

### 4. Start the development server

```bash
pnpm dev
```

Open the local URL displayed in your terminal.

### 5. Build for production

```bash
pnpm build
```

### 6. Preview production

```bash
pnpm preview
```

## 💻 Available Commands

| Command | Description |
|---|---|
| `pnpm install` | Install dependencies |
| `pnpm dev` | Start development server |
| `pnpm build` | Generate production build |
| `pnpm preview` | Preview production build |
| `pnpm format` | Format source files |

## 🔐 Privacy and Security

- Scam checking is performed locally in the browser.
- Checked messages are not intentionally persisted by the checker.
- User-submitted reports are stored in browser localStorage.
- Reports are not shared across users or devices.
- No live external threat-intelligence requests are currently connected.
- Users are advised not to enter OTPs, PINs, passwords or confidential financial information.

Browser localStorage is not a secure production database.

## ⚠️ Current Limitations

ScamPulse is an evolving prototype.

1. Detection uses predefined rules rather than a trained AI/ML model.
2. External threat-intelligence integration is not implemented.
3. Reports are stored locally in the user's browser.
4. Preloaded reports are illustrative demonstration data.
5. Detection may produce false positives and false negatives.
6. A shared community database is not implemented.
7. Authentication and moderation are not implemented.
8. Screenshot contents are not uploaded; the current form records the selected filename.
9. Automated testing is a planned improvement.

## 🔭 Future Roadmap

### Phase 1 — Detection Improvements
- Context-aware detection.
- Better URL analysis.
- Improved explanations.
- Automated testing.

### Phase 2 — Backend Integration
- Secure backend API.
- Shared report database.
- Authentication.
- Report moderation.
- Rate limiting.

### Phase 3 — Threat Intelligence
- External URL reputation services.
- Verified threat-intelligence sources.
- Evidence attribution.
- Better risk assessments.

### Phase 4 — Product Expansion
- Regional language support.
- Improved mobile experience.
- Potential messaging-platform integrations.
- Institutional awareness dashboards.

## 👥 Team ByteForce

Built for HackRush 2026 — AI/ML Track.

| Team Member | Responsibility |
|---|---|
| Naaz Juneja | Team Lead, Product Direction and Pitch |
| Sameeksha Singh | Frontend Development |
| Nehal Verma | Detection Logic and Data |
| Priya | Content, Testing and Awareness |

## ⚖️ Disclaimer

ScamPulse is an informational prototype designed to improve awareness of common digital scam patterns.

Its results are not definitive fraud determinations and should not replace independent verification or official advice.

Never share OTPs, PINs, passwords or confidential financial credentials with someone who contacts you unexpectedly.

---

### 🛡️ ScamPulse
**Pause. Check. Protect yourself.**

Built with ❤️ by Team ByteForce for HackRush 2026.

**🌐 [TRY THE LIVE DEMO](https://skid-bright-18483637.figma.site)**

**💻 [VIEW SOURCE CODE ON GITHUB](https://github.com/sameekshasingh-exe/ScamPulse)**
