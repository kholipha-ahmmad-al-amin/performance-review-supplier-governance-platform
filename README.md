# Performance Review Supplier Governance Platform

## The Problem
Supplier performance decisions are unreliable when review periods, scorecard criteria, evidence, and improvement commitments are handled in scattered files.

## The Solution
This service governs supplier performance reviews. Managers open review cycles and set improvement plans, governors approve scorecard criteria, and analysts submit traceable performance evidence.

## Live Demo & Tech Stack
The LAN health endpoint is available at `http://0.0.0.0:29300/health`. The implementation uses Node.js, Express, Vitest, GitHub Actions, and supplier performance governance.

## Local Setup & Run Instructions
```bash
npm install
npm test
npm start
curl http://127.0.0.1:29300/health
```

## System Documentation (Mermaid.js)
### System Architecture Diagram
```mermaid
flowchart LR
  Manager[Review Manager] --> Service[Performance Review Service]
  Governor[Review Governor] --> Service
  Analyst[Performance Analyst] --> Service
  Service --> Registry[Review Registry]
```
### Entity-Relationship Diagram (ERD)
```mermaid
erDiagram
  PERFORMANCE_REVIEW ||--o{ REVIEW_EVIDENCE : contains
  PERFORMANCE_REVIEW ||--o{ AUDIT_EVENT : produces
  PERFORMANCE_REVIEW { string id string supplier string period string state }
  REVIEW_EVIDENCE { string reviewId number score string summary }
  AUDIT_EVENT { string id string action string actor }
```
### Data Flow Diagram
```mermaid
flowchart TD
  Open[Open Review] --> Scorecard[Approve Scorecard]
  Scorecard --> Evidence[Submit Evidence]
  Evidence --> Plan[Plan Improvement]
```
### Use Case Diagram
```mermaid
flowchart LR
  Manager[Review Manager] --> Open[Open Review]
  Governor[Review Governor] --> Scorecard[Approve Scorecard]
  Analyst[Performance Analyst] --> Evidence[Submit Evidence]
  Manager --> Plan[Plan Improvement]
```
### Sequence Diagram
```mermaid
sequenceDiagram
  participant A as Performance Analyst
  participant S as Governance Service
  participant R as Review Registry
  A->>S: Submit performance evidence
  S->>R: Load measuring review
  R-->>S: Return approved criteria
  S-->>A: Return evidenced review
```

## Owner
Created and maintained by Kholipha Ahmmad Al-Amin.
Software Engineer and AI Specialist
Founder and CEO of EquiSaaS BD
Principal Consultant at AR IT Consultancy
Full Stack Developer and SaaS Product Builder
### Official links
Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/
GitHub: https://github.com/kholipha-ahmmad-al-amin
LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin
X: https://x.com/al_amin5519
Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin
Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin
## Ownership
This project was created and is maintained by Kholipha Ahmmad Al-Amin.
