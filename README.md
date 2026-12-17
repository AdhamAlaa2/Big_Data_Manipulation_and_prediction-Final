# Hotel bookings - Big Data project

I'm coming up with marketing campaigns for 2 hotels in Egypt (Renaissance and JW Marriott). The data has the booking details from 2017 to 2019 (119,390 bookings) with info about the customers and the services they asked for.

What I did:
- cleaned the data (missing values, duplicates, weird values...)
- made charts to get insights from the data
- came up with promotions for each hotel using PySpark queries
- used SparkML to predict if a booking will be canceled

## Notebooks

- `ProjectBigData.ipynb` - cleaning, charts and the promotion queries for each hotel
- `SparkML_Project.ipynb` - 3 models that predict cancellations

## Results (test data)

| Model | Accuracy | AUC | Precision (canceled) | Recall (canceled) |
|---|---|---|---|---|
| Just saying "not canceled" every time | 72.6% | 0.5 | - | 0% |
| Random Forest | 74.9% | 0.812 | 95.6% | 8.6% |
| **Gradient Boost** | **79.8%** | **0.835** | 69.2% | 47.3% |
| Logistic Regression | 77.7% | 0.787 | 67.3% | 36.0% |

Gradient Boost catches about half of the cancellations and around 7 out of 10 of its "will cancel" guesses are right. Lead time, price (adr) and number of special requests matter the most.

## Notes

- 32,259 rows were exact copies, they're removed so the same booking can't be in train and test
- columns that are only known after the booking (assigned room, booking changes, waiting list days) aren't used
- the encoding is fitted inside the pipeline so it only learns from train
