# 🧪 Manual Testing Project — E-Commerce Web Application

![Testing](https://img.shields.io/badge/Testing-Manual-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Test Cases](https://img.shields.io/badge/Test%20Cases-40%2B-orange)
![Bugs Found](https://img.shields.io/badge/Bugs%20Found-5-red)
![Tool](https://img.shields.io/badge/Tool-Excel-217346)

---

## 📌 Project Overview

This project involves end-to-end **manual testing** of an e-commerce web application built on **OpenCart**, a widely used open-source shopping platform.

The goal was to validate all critical user-facing features, identify defects, and document them in a structured, professional format — simulating a real-world QA process.

**Application Under Test:** [OpenCart Demo](https://demo.opencart.com)  
**Testing Type:** Functional Black-Box Manual Testing  
**Environment:** Chrome 120 / Windows 11  

---

## 📁 Project Structure

```
qa-manual-testing/
│
├── Project1_Manual_Testing.xlsx     ← Main deliverable (4 sheets)
│   ├── 📋 Test Plan                 ← Scope, objectives, approach
│   ├── 🧪 Test Cases                ← 40+ detailed test cases
│   ├── 🐛 Bug Report                ← 5 documented bugs
│   └── 📊 Metrics Dashboard         ← Pass/fail summary & sign-off
│
└── README.md                        ← You are here
```

---

## 📋 Test Plan Summary

| Field | Details |
|-------|---------|
| Project | E-Commerce Web App (OpenCart Demo) |
| Testing Type | Functional Manual Testing (Black-Box) |
| Modules Covered | Registration, Login, Search, Cart, Checkout, Security |
| Test Design Techniques | Equivalence Partitioning, BVA, Decision Table |
| Tools Used | Excel (Test Cases), JIRA (Bug Tracking), Snipping Tool (Screenshots) |
| Entry Criteria | Build deployed, requirements signed off, test environment ready |
| Exit Criteria | 95%+ execution, no critical/high open bugs, sign-off received |

---

## 🧪 Test Cases — At a Glance

| Module | Total TCs | Passed | Failed |
|--------|-----------|--------|--------|
| 👤 User Registration | 8 | 7 | 1 |
| 🔐 Login & Logout | 7 | 7 | 0 |
| 🔍 Product Search | 7 | 6 | 1 |
| 🛒 Shopping Cart | 8 | 7 | 1 |
| 💳 Checkout & Orders | 8 | 8 | 0 |
| 🔒 Security & Edge Cases | 2 | 2 | 0 |
| **Total** | **40** | **37** | **3** |

**Overall Pass Rate: 92.5%** ✅

---

## 🐛 Bugs Found

| Bug ID | Title | Severity | Priority | Status |
|--------|-------|----------|----------|--------|
| BUG_001 | Password special character rule not enforced during registration | Medium | High | Open |
| BUG_002 | Empty search query shows blank results page instead of helpful message | Low | Medium | Open |
| BUG_003 | Adding product with qty=0 doesn't show an error | Medium | Medium | Open |
| BUG_004 | Cart badge count incorrect after removing one of two identical items | High | High | Open |
| BUG_005 | Order confirmation email delayed more than 10 minutes | Medium | High | In Progress |

---

## 🔍 Test Design Techniques Used

### Equivalence Partitioning (EP)
Divided inputs into valid and invalid groups, tested one value from each group to maximize coverage efficiently.

**Example:** Password field (min 8 chars)
- Valid partition → tested with `Test@123` (8 chars) → **Pass**
- Invalid partition → tested with `Test@12` (7 chars) → **Pass** (error shown correctly)

---

### Boundary Value Analysis (BVA)
Tested at the exact edges of valid input ranges — where most bugs hide.

**Example:** Quantity field in cart
- Tested: 0 (below min), 1 (valid min), 99 (valid max), 100 (above max)
- Found: qty=0 does not show error → **BUG_003**

---

### Decision Table Testing
Used for scenarios with multiple conditions leading to different outcomes.

**Example:** Discount eligibility (member + purchase amount)
- Tested all 4 combinations of Member (Yes/No) × Purchase > ₹500 (Yes/No)

---

## 📊 Metrics Summary

| Metric | Value |
|--------|-------|
| Total Test Cases Written | 40 |
| Total Executed | 40 (100%) |
| Passed | 37 |
| Failed | 3 |
| Pass Rate | 92.5% |
| Total Bugs Found | 5 |
| High Priority Bugs | 2 |
| Medium Priority Bugs | 3 |
| Release Decision | 🔴 **HOLD** — BUG_001 & BUG_004 must be fixed |

---

## 🗂️ How to Use the Excel File

1. **Download** `Project1_Manual_Testing.xlsx`
2. **Open** in Microsoft Excel or Google Sheets
3. Navigate through the 4 sheets:
   - Start with `📋 Test Plan` — understand scope and approach
   - Go to `🧪 Test Cases` — review all 40 test cases with Pass/Fail status
   - Check `🐛 Bug Report` — see all 5 documented bugs with steps to reproduce
   - View `📊 Metrics` — see the execution summary and sign-off status

---

## 🚀 How to Reproduce the Tests Yourself

1. Open the application: **https://demo.opencart.com**
2. Open the `🧪 Test Cases` sheet
3. For each test case:
   - Read the **Precondition** — set up the required state
   - Follow the **Test Steps** — perform each action exactly
   - Use the **Test Data** — enter the exact values specified
   - Compare with **Expected Result** — did it match?
   - Mark **Status** as Pass ✅ or Fail ❌
   - If Fail → document in the `🐛 Bug Report` sheet

---

## 💡 Key Learnings

- Practiced real-world **STLC** (Software Testing Life Cycle) from test planning to closure
- Applied **black-box testing** techniques without access to source code
- Discovered that most bugs appear at **boundary conditions** (qty=0, 7-char password)
- Learned the difference between **severity** (technical impact) and **priority** (business urgency)
- Understood how a **QA sign-off** decision is made before a release

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Microsoft Excel | Writing test cases, bug reports, metrics |
| Chrome Browser | Executing test cases |
| Snipping Tool | Capturing screenshots for bug reports |
| JIRA (simulated) | Bug tracking workflow reference |

---

## 👤 Author

**QA Engineer** — Trainee Testing Engineer  
📍 Mangalore, Karnataka, India  
🔗 [LinkedIn](https://www.linkedin.com/in/sncharanraj) | [GitHub](https://github.com/sncharanraj)

---

## 📄 License

This project is for portfolio and educational purposes only.  
The application tested (OpenCart Demo) is publicly available at https://demo.opencart.com.
