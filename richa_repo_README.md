# Playwright Automation Framework

> **Built by Richa** | QA Engineer (7+ yrs Siemens) → SDET  
> A production-grade test automation framework built from scratch using Playwright + TypeScript

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Playwright](https://img.shields.io/badge/Playwright-v1.50+-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📌 About This Project

This framework is being built over 8 weeks as part of my transition from Manual QA to SDET. It covers everything from basic E2E tests to API testing, BDD with Cucumber, CI/CD integration, and AI-assisted test generation.

**Live progress:** Week-by-week commits show real growth — not a finished project uploaded all at once.

---

## 🗂️ Framework Architecture

```
playwright-automation-framework/
├── tests/
│   ├── e2e/              # End-to-end UI tests
│   ├── api/              # API-only and hybrid UI+API tests
│   └── visual/           # Visual regression tests
├── pages/                # Page Object Model classes
│   ├── LoginPage.ts
│   ├── ProductPage.ts
│   └── CartPage.ts
├── fixtures/             # Custom Playwright fixtures
├── features/             # Cucumber BDD feature files
├── step-definitions/     # BDD step definitions
├── utils/                # Helpers, test data, config
├── .github/
│   └── workflows/
│       └── playwright.yml  # CI/CD pipeline
├── playwright.config.ts
└── README.md
```

---

## 🚀 Tech Stack

| Tool | Purpose |
|------|---------|
| [Playwright](https://playwright.dev) | Browser automation |
| TypeScript | Type-safe test code |
| Cucumber / Gherkin | BDD framework |
| GitHub Actions | CI/CD pipeline |
| Allure | Test reporting |
| GitHub Copilot | AI-assisted test generation |

---

## ⚙️ Getting Started

### Prerequisites
- Node.js 18+
- npm 8+

### Installation
```bash
git clone https://github.com/richa-sdet/playwright-automation-framework
cd playwright-automation-framework
npm install
npx playwright install
```

### Running Tests
```bash
# Run all tests
npx playwright test

# Run with UI mode (best for development)
npx playwright test --ui

# Run specific browser only
npx playwright test --project=chromium

# Run BDD scenarios
npm run test:bdd
```

---

## 🤖 AI-Assisted Testing

One of the unique aspects of this framework is the integration of AI tools into the testing workflow:

- **GitHub Copilot** — auto-generates test cases from user stories
- **LLM test strategy** — uses Claude/ChatGPT to analyse requirements and suggest edge cases
- **AI locator healing** — uses AI to suggest updated selectors when UI changes

*Documentation on AI workflows coming in Week 4.*

---

## 📅 Build Progress

| Week | Focus | Status |
|------|-------|--------|
| Week 0 | JavaScript / TypeScript basics | ⏳ In progress |
| Week 1 | Setup, config, first tests | 🔜 Upcoming |
| Week 2 | Locators & Page Object Model | 🔜 Upcoming |
| Week 3 | Assertions, waits & debugging | 🔜 Upcoming |
| Week 4 | API testing & AI integration | 🔜 Upcoming |
| Week 5 | Cross-browser & network mocking | 🔜 Upcoming |
| Week 6 | BDD Cucumber + CI/CD | 🔜 Upcoming |
| Week 7 | Visual regression & AI Agents | 🔜 Upcoming |
| Week 8 | Polish, interviews & offer | 🔜 Upcoming |

---

## 🌐 Test Sites Used
- [NopCommerce Demo](https://demo.nopcommerce.com) — E2E e-commerce flows
- [OrangeHRM Demo](https://opensource-demo.orangehrmlive.com) — HR app scenarios
- [The Internet](https://the-internet.herokuapp.com) — Edge case practice

---

## 📬 Contact

**Richa** — QA Engineer transitioning to SDET  
Open to automation QA opportunities in Bangalore  
[LinkedIn](#) | [GitHub](https://github.com/richa-sdet)
