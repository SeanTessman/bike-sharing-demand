# Bike-Sharing Demand: EDA and Prediction

Looks at two years (2011–2012) of daily bike-sharing rentals: checks the data quality, explores how demand changes over time, by season and by weather, then predicts daily rentals.

**Full report:** [`_exam_bike_SeanTessman.pdf`](_exam_bike_SeanTessman.pdf)

## What's in it

- **Data quality:** 731 daily records, no missing values or duplicate dates, and `cnt` always equals `casual + registered`
- **Exploratory analysis:** average demand is about 4,500 rentals a day. 2012 averaged about 2,200 more rentals a day than 2011. Demand peaks in summer and fall and drops off in bad weather
- **Modeling:** a time-ordered 80/20 train/test split (no random shuffling, so no future data leaks into training). `casual` and `registered` are left out because they add up to the target

| Model | Test RMSE | Test R² |
|---|---|---|
| Ridge regression (one-hot encoded, CV-tuned alpha) | 1,105 | 0.652 |
| Random forest | 1,094 | 0.660 |

## Stack

Python · pandas · scikit-learn · Matplotlib · Quarto
