# Release & Deployment Checklist

## Release Administration

### Code Check-in, Commits & Code Freeze
- **Owners:** Leads  
- **Links / Dates:**  
  - [Master Branch](https://github.com/COSS-India/ai4i-contribute)

### Screening of Documents & Code
- Remove unintended references (e.g., Bhashini / Adoptopers)  
- **Owners:** Leads + Developers  

### Enable Issues, Discussions & Wiki
- **Owners:** Program Manager + Architect  
- **Links:**  
  - **Wiki:** https://github.com/COSS-India/ai4i-contribute/wiki  
  - **Issues:** https://github.com/COSS-India/ai4i-contribute/issues  
  - **Discussions:** https://github.com/COSS-India/ai4i-contribute/discussions

### Add Necessary Licenses
- **Owners:** Program Manager + Architect  
- **License Link:**  
  - https://github.com/COSS-India/ai4i-contribute?tab=MIT-1-ov-file#

---

## 1. Development Standards

### Git Branching
- **Flow:** `Feature → dev → stage → master`  
- **Owners:** All Developers

### Coding Guidelines
- **Owners:** Leads + Developers

### Unit Tests
- **Tests Written & Passed**  
  - **Owners:** Developers  
  - **Link:** https://github.com/COSS-India/ai4i-contribute/tree/release/v0.2/backend/tests
- **Unit Test Case Reports Published**  
  - **Owners:** Leads  
  - **Artifacts:** https://github.com/COSS-India/ai4i-contribute/tree/release/v0.2/backend/tests

---

## 2. Build & Packaging

### Build Creation
- APK, SPA, or other artifacts  
- **Owners:** Leads  
- **Artefacts / Dates:** _(add)_

### Build Upload
- Upload build to repo or deployment bucket  
- **Owners:** Leads  
- **Backend Link:** https://github.com/COSS-India/ai4i-contribute/tree/release/v0.2/backend

---

## 3. Infrastructure & Environment Setup

### DEV & STAGE/TEST Environments
- Maintained separately  
- **Owners:** DevOps / Infra  
- _Currently only Dev instance is active_

### Infra Readiness Validated
- **Owners:** DevOps

### Deployment Scripts Validated
- **Owners:** DevOps

### Model / Config Versioning
- **Owners:** ML Engineer / Developer  
- **Git Link:** _(add)_

---

## 4. Documentation Requirements

### Git Release Notes Updated
- **Owners:** Lead + Architect  
- **Git Link:** https://github.com/COSS-India/ai4i-contribute/releases/tag/v1.1

### Git Wiki Updated
- Features, architecture, APIs  
- **Owners:** Lead  
- **Git Link:** https://github.com/COSS-India/ai4i-contribute/wiki

### Git README Updated
- **Owners:** Lead  
- **Link:** https://github.com/COSS-India/ai4i-contribute/blob/release/v0.2/README.md

---

## 5. Review & Approval Workflow

### Code Review
- **Owners:** Lead + Architect

### Merge to `dev`
- After approval  
- **Owners:** Developer

### Deploy to Stage
- **Owners:** DevOps

### QA Signoff
- **Owners:** QA Lead

### UAT with Product Team
- **Owners:** PM

### Merge to `master`
- After UAT signoff  
- **Owners:** Lead

---

## 6. Testing Lifecycle

### QA Testing

#### QA Test Case Document
- **Owners:** QA Lead  
- **Link:** https://docs.google.com/spreadsheets/d/1Gl7_OsoBk2pb7LrxFFdFAXAB8nx-FhaB/edit?gid=848910690#gid=848910690

#### Functional Testing Completed
- **Owners:** QA Lead  
- **Link:** https://docs.google.com/spreadsheets/d/1KcMktOH2hfnTzBt5TXqwIt7JL43N7O03/edit?gid=715440193#gid=715440193

#### Regression Testing Completed
- **Owners:** QA Lead  
- **Link:** https://docs.google.com/spreadsheets/d/1LUg69Ehxs98n63LpYesGVZkSCJDA-CfX/edit?gid=1108852424#gid=1108852424

#### QA Testing Results
- **Owners:** QA Lead  
- **Link:** https://docs.google.com/spreadsheets/d/1QK_Z81Aqb0Yw99vFi-FUxJWzZNtt39llcBladtYOfeE/edit?gid=91439659#gid=91439659

#### QA Signoff
- **Owners:** QA Lead  
- **Link:** https://docs.google.com/spreadsheets/d/1KcMktOH2hfnTzBt5TXqwIt7JL43N7O03/edit?gid=715440193#gid=715440193

---

### User Acceptance Testing (UAT)

#### UAT with Product Team
- **Owners:** PM  
- **Report Link:** _(add)_

#### UAT Signoff
- **Owners:** PM  
- **Signoff Link:** _(add)_

---

## 7. Release Visibility

### Demo / Walkthrough Video
- **Owners:** Lead + QA Lead + BA  
- **Video Link:** https://github.com/COSS-India/ai4i-contribute/wiki/Demo-Videos

### Upload Demo Video to YouTube (Internal)
- **Owners:** Program Manager  
- **Video Link:** https://github.com/COSS-India/ai4i-contribute/wiki/Demo-Videos

### Add Demo Link to Wiki / Release Notes
- **Owners:** Lead  
- **Link:** https://github.com/COSS-India/ai4i-contribute/wiki/Demo-Videos

---

## 8. Client & Stakeholder Communication

### Client Demo
- **Owners:** PM + Program Manager  

### Capture Client Feedback
- **Owners:** QA Lead  

### Client Confirmation
- **Owners:** Program Manager  

### Release Email (Notes + Video + Support Contacts)
- **Owners:** Program Manager  
