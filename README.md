# Predicting COVID-19 Deaths Two Weeks Ahead

If you know how many COVID cases a country has today, can you predict how many people will die there two weeks from now? That's the whole question behind this project.

The two-week gap isn't arbitrary. People don't catch COVID and die the same day — there's usually a stretch of time between infection and death, if it gets that bad. So today's case counts should, in theory, tell you something real about deaths two weeks down the road. We wanted to see how much.

## The headline finding

Cases alone get you surprisingly far. A model with a single variable — just today's case count — still picks up real signal about deaths two weeks later.

But cases aren't the whole story. A country with an older population, more diabetes, more heart disease, or less vaccination coverage turns the same number of cases into more deaths. When we added those demographic and health factors, the models moved in exactly the direction you'd expect: older, sicker populations die more.

The more interesting result was a trap we almost fell into. Our fanciest models *looked* like the clear winners — the kitchen-sink model hit a training R² of 0.96, and the best test RMSE came from a model leaning on ICU and vaccination data. But those variables are missing for most of the world. So that "winning" model was only scored on **2,372** country-days, almost all from wealthy countries with complete reporting, while the simple cases-only model had to compete across **56,495** rows — every country on the planet, including the places where the only thing reliably reported is case counts.

So the honest takeaway: the complex model is more accurate in a narrow, well-reported corner of the world. The simple model is more *useful* if you actually want to predict deaths anywhere.

## What's in here

The full analysis lives in [`CPSC375_COVID_Project.ipynb`](CPSC375_COVID_Project.ipynb). GitHub renders it inline, so you can just click and read top to bottom. It walks through:

- **Data loading** — COVID time series from [Our World in Data](https://github.com/owid/covid-19-data), demographic and health indicators from the World Bank
- **Wrangling** — filtering to real countries over 1M people, and building the two-weeks-ahead death target with a date-shifted self-merge
- **Feature engineering** — turning rates into absolute counts, log-scaling population, normalizing cases per capita
- **Modeling** — five linear regression models, from a one-variable baseline to a twelve-variable kitchen sink
- **Evaluation** — training on 2022, testing on 2023, comparing RMSE and per-country error

## A few things I'd do differently

The per-country errors swing wildly — Japan comes out at an RMSE of 354, Ireland at 1.98. That's not really the model being good or bad at those countries; it's just that Japan has more people, so bigger absolute death counts and bigger absolute errors. Predicting deaths *per million* instead of raw deaths would make that comparison far more meaningful. That's the first thing I'd change in a v2.

## Built with

Python, pandas, statsmodels, scikit-learn, matplotlib, seaborn. Originally written in Google Colab.

## The team

A CPSC 375 (Spring 2026) final project by Moksh Patel, Elnaz Vakili, and Sebastian Pfander.
