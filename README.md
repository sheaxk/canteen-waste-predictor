# Canteen Waste Predictor

Final project for the Building AI course

## Summary

Canteen Waste Predictor is an AI tool that predicts how many portions of each dish a school or office canteen will actually sell on a given day. By cooking closer to real demand, canteens can cut food waste and save money.

## Background

Canteens usually decide how much to cook based on habit and gut feeling. This leads to two problems:

* **Too much food** is cooked, and the leftovers are thrown away. This wastes money, ingredients and energy.
* **Too little food** is cooked, and the most popular dishes run out. Customers leave unhappy.

Demand depends on things that are easy to record but hard to weigh in your head: the weekday, the weather, whether there are exams or events, and what dish is on the menu. I want to help canteen staff make this decision with data instead of guesswork.

My motivation is simple: wasted food is a problem that is small for each kitchen but large when added up, and a basic model can already help.

## How is it used?

The canteen manager opens the tool each morning and enters a few details:

* the date (the weekday is worked out automatically)
* the weather (sunny, rainy, hot, cold)
* whether there is a special event or exam period
* the menu for the day

The tool returns a suggested number of portions to prepare for each dish. After service, the manager types in how many portions were actually sold, and this is added to the dataset so the predictions improve over time.

**Users:** canteen managers and kitchen staff in schools, universities and workplaces.

**Context:** it is used once a day, before cooking starts. It needs no special hardware, just a phone or laptop.

## Data sources and AI methods

**Data:** the canteen's own daily sales records (date, dish, portions cooked, portions sold, leftovers), combined with free weather history and the school or company calendar. A few months of daily records is enough to start. No personal data about customers is needed.

**AI methods:**

* **Regression** to predict the number of portions sold from the input features. I would start with linear regression as a baseline, then try k-nearest neighbors and a small neural network.
* **Train/test split and cross-validation** to check that the model works on days it has not seen and is not just memorizing the past.
* **Baseline comparison:** the model is only useful if it beats a simple rule such as "cook the same as last week on the same weekday".

## Challenges

* The tool only works as well as the data it gets. Missing or inconsistent records will hurt accuracy.
* Sales are not the same as demand: if a dish sold out early, the real demand was higher than the recorded sales.
* Unusual days (holidays, sudden weather changes, one-off events) are rare, so the model will predict them poorly.
* The tool should suggest, not decide. Staff must still be able to override it.
* A new canteen has no history, so it needs a few weeks of data collection before predictions are reliable.

## What next?

* Collect real sales data from a pilot canteen and test the predictions against the baseline rule.
* Add a simple web or mobile interface for entering data and viewing predictions.
* Show a confidence range (for example "80 to 100 portions") instead of a single number.
* Extend the idea to ingredient ordering, so the canteen buys what it will actually need.

## Acknowledgments

* Building AI course by Reaktor and the University of Helsinki
* Weather history from open public data sources
