# F.R.A.U.D.S

**Upload a bank transaction history, get back a ranked list of suspicious transactions, each with the reason it was flagged.**

F.R.A.U.D.S (Financial Retrospective Analytics and User Decision System) is a full-stack fraud detection platform built as a capstone project at Sheridan College. It combines machine learning, anomaly detection and hand-written rules, then explains each flag in plain language so a reviewer knows where to look first.

## 🏆 Recognition

- **Winner, Data Analytics category:** Sheridan College Computer Science Capstone Showcase, 2026
- **Featured in the Sheridan Newsroom:** [read the article](https://www.sheridancollege.ca/newsroom/articles/science-technology/2026-computer-science-degree-capstone-showcase) (May 5, 2026)

<p align="center">
  <a href="https://www.sheridancollege.ca/newsroom/articles/science-technology/2026-computer-science-degree-capstone-showcase">
    <img src="https://raw.githubusercontent.com/F-R-A-U-D-S/.github/main/profile/sheridan-article.png" alt="Sheridan Newsroom article section about F.R.A.U.D.S" width="650">
  </a>
  <br>
  <sub>From the Sheridan Newsroom. Article by Jon Kuiperij, photo by Marianne Sy-Lucero.</sub>
</p>

## How it works

```mermaid
flowchart LR
    A[Upload CSV] --> B[Map the bank's columns<br/>and clean the data]
    B --> C[Encrypted storage<br/>on S3]
    C --> D[Score every<br/>transaction]
    D --> E[Ranked results<br/>with reasons]
    E --> F[Dashboard]
    E --> G[CSV or PDF report<br/>by email link]
```

Four signals feed one review-priority score:

| Signal | Weight | What it catches |
| --- | --- | --- |
| XGBoost | 60% | Patterns learned from labelled fraud |
| Isolation Forest | 15% | Transactions unlike the rest of the account's history |
| Rules | 15% | Known red flags, such as a country change within 60 minutes |
| Random Forest | up to 10% | A second opinion, counted most when XGBoost is unsure |

SHAP values turn each XGBoost flag into reasons like "Merchant rarely used" or "Unusual transaction time".

## Repositories

| Repository | What's inside | Built with |
| --- | --- | --- |
| [frauds-frontend](https://github.com/F-R-A-U-D-S/frauds-frontend) | Upload flow, results dashboard, admin panel | React 19, TypeScript, Vite, MUI, React Admin |
| [frauds-backend](https://github.com/F-R-A-U-D-S/frauds-backend) | API, scoring pipeline, encryption, reports | FastAPI, SQLAlchemy, scikit-learn, XGBoost, SHAP, AWS |
| [frauds-model](https://github.com/F-R-A-U-D-S/frauds-model) | Synthetic data generation and model training | Python, pandas, scikit-learn, XGBoost |

## Highlights

- **Explainable results:** every flag from the main model comes with its top reasons.
- **Works across banks:** a saved column mapping lets each bank's CSV format be uploaded as is.
- **Encrypted files:** each file is encrypted with its own key before upload, then again at rest with AWS KMS.
- **Role-based access:** admin-only user management and activity stats.
- **Automated deployment:** GitHub Actions deploys the API to EC2.

The models are trained on synthetic transactions, not real customer data.

📊 [Project presentation (PowerPoint)](https://github.com/user-attachments/files/27450698/FRAUDS.Elaboration.Defense.pptx)


## Team

Built by Tauheed Attar, Mat Nocera-Iozzo and Marko Tanasijevic.
