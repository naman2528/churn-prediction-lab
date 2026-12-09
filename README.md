# Churn Prediction Lab

Logistic regression written from scratch that predicts which customers will leave, with a live training curve, ROC/AUC, adjustable threshold and a single-customer risk scorer.

**Live demo:** https://YOUR-GITHUB-USERNAME.github.io/churn-prediction-lab/  *(works after you enable GitHub Pages, see below)*

## What it shows
- 3,000 synthetic telecom customers, 80/20 train/test split (fixed seed)
- ROC-AUC 0.79 on the held-out test set
- 41% of churners found in the riskiest 20% of customers
- Always predicting "nobody churns" gets 67% accuracy but 0% recall, which is why accuracy alone misleads

> **Data note:** the data is synthetic, generated in the browser with a fixed random seed, so every number is reproducible. This project demonstrates the method, not results from a real company.

## How it works
- Features are standardised with training statistics only, so nothing leaks from the test set
- Model: logistic regression, batch gradient descent, L2 regularisation
- Metrics: log-loss curve, ROC curve and AUC, confusion matrix, precision, recall, F1, top-20% capture

## Run it locally
It is a single self-contained file with no build step and no dependencies. Open `index.html` in any modern browser.

## Host it free with GitHub Pages
Repository **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**. After a minute the demo is live at the link above.

## Tech
Plain HTML, CSS and JavaScript. Charts are drawn on canvas. Topics: machine-learning, logistic-regression, classification, churn-prediction, javascript, data-science.

## Author
YOUR NAME · [LinkedIn](https://www.linkedin.com/in/your-handle) · [Portfolio](https://your-portfolio-url)

Licensed under the MIT License.
