# SIU Claim Triage

**Live dashboard:** https://joakimarun.github.io/siu-claim-triage/

This dashboard helps auto insurance fraud investigators decide which incoming claims to investigate first, using a cross-validated Random Forest risk score built on 15,420 real U.S. claims that catches 37.3% of fraud in the riskiest 10% of claims.

## What it does

- **Choose review capacity:** top 5%, 10% or 20% of claims.
- **See fraud captured at that capacity**, comparing Random Forest, gradient boosting and a logistic regression baseline.
- **Work a ranked queue** of 2,000 scored claims, highest risk first.
- **Check the evidence:** cross-validated PR-AUC (Random Forest 0.264 vs. 0.156 baseline over 15 shared folds) and the features the model relies on most.

## Limits

- Decision support only: it ranks claims for review and never decides fraud or denies a claim. The investigator makes the final call.
- Built on 1994–1996 claims ([Kaggle vehicle insurance claim fraud dataset](https://www.kaggle.com/datasets/shivamb/vehicle-claim-fraud-detection)). It needs validation on current claims before any real use.

## Tech

A single self-contained HTML file (HTML, CSS and JavaScript, with the data built in). Models were built in Python with scikit-learn. The dashboard was built with AI assistance (Claude), and every number was checked against the notebook outputs.

## Résumé sentence
This dashboard helps auto insurance fraud investigators decide which incoming claims to investigate first, using a cross-validated Random Forest risk score built on 15,420 real U.S. claims that catches 37.3% of fraud in the riskiest 10% of claims.
