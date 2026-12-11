---
title: "World Cup Match Predictor"
summary: "Predicts international match results from each team's actual starting XI."
stack: ["Python", "scikit-learn", "pandas", "NumPy", "Jupyter"]
weight: 26
repo: "https://github.com/PriyanshuAnsh/fifa-worldcup-predictor"
period: "2026"
group: "AI & developer tools"
---

## What it is

A model that predicts the result of an international football match (team A win, draw or team B win) from the **starting eleven** of each side. Change the lineup and the prediction changes.

## Why I built it

Most predictors rate teams as a whole, but a team without its best players is a different team. I wanted to see how much of a result can be explained by who actually takes the field, and to evaluate it honestly instead of chasing an impressive-looking number.

## How it works

- Each player's strength comes from EA FC26 ratings. A lineup is turned into team features: average rating, star power, and goalkeeper, defense, midfield and attack strength.
- A logistic regression model maps the gap between the two lineups to win, draw and loss probabilities.
- Separate scripts to train once, predict from a lineup file, and evaluate.

## Results

- **About 55% three-way accuracy**, against 46% for always picking the favourite. Published models and bookmakers sit around 53 to 58%, because draws are close to random.
- **83% top-2 accuracy** and **76% accuracy** when ignoring draws.

The README explains why any model claiming around 90% on this task is leaking the answer.
