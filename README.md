<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Krutik Patel: Software Engineer" width="100%" />
</picture>

## ✦ About

I build full-stack applications and cloud services for data-intensive financial products. At Citigroup, I developed Python and FastAPI backends alongside React and TypeScript frontends on AWS, handling **15,000+ daily banking transactions** across payment and risk workflows. I'm strongest at designing secure, production-grade APIs, optimizing database queries and caching layers, and shipping reliable microservices with comprehensive testing. I combine backend rigor with frontend clarity to solve problems that matter to analysts, traders, and operations teams.

## ✦ Selected work

| Project | What it does | Impact | Stack |
|---------|-------------|--------|-------|
| **Citigroup Payment & Risk Platform** | Secure transaction processing, ML-powered forecasting, event-driven monitoring | **40%** faster analyst research; **96%** forecasting accuracy; **35%** lower latency | Python, FastAPI, React, TypeScript, AWS, Kafka, LangChain, Pinecone, MLflow |
| **Mphasis Lending & Payments** | Reconciliation automation, customer onboarding, transaction pipelines | **97%** reconciliation accuracy; **34%** faster onboarding; **38%** quicker loan processing | Python, PostgreSQL, MongoDB, Azure, pandas, Kafka, Redis |
| **order-router** | Full-stack order routing for homewares; optimizes warehouse and store shipments while preventing overselling | Reliable inventory reservation across distributed fulfillment | TypeScript, Express, React, MongoDB, Vitest |
| **idempotent-payouts** | Courier payouts API for marketplaces; safely resumes interrupted transfers and prevents duplicate payouts on retries | Fault-tolerant payment processing for high-volume marketplaces | TypeScript, Express, SQLite, Supertest |

<details><summary>Citigroup Payment & Risk Platform, in depth</summary>

**The problem**
Financial institutions need to process thousands of daily transactions while maintaining security, accuracy, and speed. Analysts spent excessive time researching transaction patterns and forecasting risks manually. Transaction processing latency and manual review bottlenecks slowed settlement cycles.

**The approach**
Built event-driven microservices with Apache Kafka to decouple payment and risk workflows. Implemented retrieval-augmented generation (RAG) pipelines using LangChain and Pinecone. Integrated machine learning models with MLflow to automate forecasting. Optimized GraphQL microservices and Redis caching for liquidity monitoring and credit-risk analytics. Hardened CI/CD and AWS deployments with GitHub Actions, Docker, Kubernetes, and Terraform.

**The result**
Reduced analyst research time by **40%**, improved forecasting accuracy from **82% to 96%**, cut transaction latency by **35%**, and decreased manual review effort by **45%**. Monitored releases with CloudWatch, contributing to 25% fewer production incidents.

</details>

<details><summary>Mphasis Lending & Payments, in depth</summary>

**The problem**
Lending and payment services struggled with reconciliation accuracy (84%) and slow loan processing. Customer onboarding was manual and time-consuming. Exception detection in transaction pipelines was reactive rather than proactive.

**The approach**
Automated reconciliation with SQL query optimization and event-driven validation. Secured RESTful APIs for customer onboarding with OAuth 2.0 and JWT authentication. Engineered Python, pandas, and Kafka data pipelines to transform transaction records and track settlements. Reduced loan processing time by 38% with Redis caching and database performance tuning in backend lending services.

**The result**
Improved reconciliation accuracy from **84% to 97%**, shortened onboarding time by **34%**, reduced loan processing by **38%**, and accelerated exception detection by **45%**. Diagnosed production issues in lending and payments through debugging and root cause analysis, contributing to 27% faster incident resolution.

</details>

## ✦ Experience

| Period | Role | Company | Highlights |
|--------|------|---------|-----------|
| *Jan 2026 – Dec 2026* | Full Stack Developer | Citigroup, USA | Processed **15,000+** daily transactions; cut analyst research time by **40%**; improved forecasting accuracy to **96%**; reduced latency by **35%** with event-driven microservices. |
| *May 2021 – Jul 2023* | Python Developer | Mphasis, India | Handled **500,000+** monthly transactions with **99.8%** accuracy; improved reconciliation from **84% to 97%**; shortened onboarding by **34%**; accelerated exception detection by **45%**. |

## ✦ Credentials

- **Master of Science** in Computer Science, University of Texas at Arlington (Dec 2025)
- **B.Tech** in Computer Science, CHARUSAT University (May 2023)
- **Machine Learning** certification, Andrew Ng (Stanford / DeepLearning.AI)
- **AI For Everyone** certification, Andrew Ng (DeepLearning.AI)

## ✦ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,js,ts,cpp,cs,css,html,fastapi,django,flask,nodejs,express,react,nextjs,materialui,tailwind&theme=dark&perline=8" alt="py, js, ts, cpp, cs, css, html, fastapi, django, flask, nodejs, express, react, nextjs, materialui, tailwind" />
</p>

<p align="center"><a href="mailto:pkrutik816@gmail.com"><b>Email</b></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/krutik-d-patel/"><b>LinkedIn</b></a> &nbsp;·&nbsp; <a href="https://krutik-patel-portfolio.vercel.app/"><b>Website</b></a> &nbsp;·&nbsp; <a href="https://github.com/sphacker007"><b>GitHub</b></a></p>

## ✦ Projects

- [approval-router](https://github.com/sphacker007/approval-router) — A MERN-style application that routes purchase requisitions through validated approval matrices for procurement teams.
- [record-migrator](https://github.com/sphacker007/record-migrator) — A TypeScript tool for veterinary clinics that safely upcasts and incrementally migrates patient records across MongoDB schema versions.
- [cursor-paginator](https://github.com/sphacker007/cursor-paginator) — A TypeScript bank-transactions API for budgeting apps and accounting integrations, with signed keyset pagination and a change feed for reliable synchronization.
- [idempotent-payouts](https://github.com/sphacker007/idempotent-payouts)
- [order-router](https://github.com/sphacker007/order-router) — A full-stack order-routing system for a homewares brand that optimizes warehouse and store shipments while reserving inventory without overselling.
- [auction-bidding-app](https://github.com/sphacker007/auction-bidding-app) — A charity silent-auction app for event guests that accepts proxy bids, extends closing times, and calculates winners and settlement totals.
- [vehicle-day-billing](https://github.com/sphacker007/vehicle-day-billing) — A TypeScript API helps trucking fleets calculate per-vehicle-day telematics subscription invoices and reconcile late-reported changes.
- [api-version-manager](https://github.com/sphacker007/api-version-manager) — A TypeScript and Express API version manager that helps parcel-shipping teams evolve contracts while serving older merchant integrations.
- [grade-dropper](https://github.com/sphacker007/grade-dropper) — A course gradebook for instructors that calculates exact grades, optimally drops scores, and explains current, projected, and what-if outcomes.
- [kitchen-display-system](https://github.com/sphacker007/kitchen-display-system) — A restaurant kitchen display system that schedules dish steps across station capacities so each table's course finishes together.
