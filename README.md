# Destination Recommender

## Task
Suggest 3 destinations based on budget, trip length and interests.

## Data source
destinations.csv contains 13 destinations. It is SYNTHETIC (made-up) data created for learning. Costs are in USD, are not real prices and assume travel from Pakistan.

## Method
A rule-based scoring system:
1. Total cost = travel cost + daily cost x number of days.
2. Destinations over budget are removed.
3. The rest are scored on interests (60%), trip length (25%) and budget (15%).
4. The top 3 are shown.

Users can enter their own choices and limit results to places in Pakistan. The system checks the input, explains each match and shows a score chart.

## Results
All 5 test users received 3 suggestions.

| User | Suggestions |
|---|---|
| Student | Swat, Murree, Hunza |
| Couple | Bali, Dubai, Bangkok |
| History lover | Cairo, Istanbul, Taxila |
| Family | Sri Lanka, Maldives, Bali |
| Very low budget | Taxila, Swat, Murree |

## Limitations
- Prices are made up and the dataset is small.
- Visas, weather and seasons are not considered.
- Score weights were chosen by hand.
- Some user choices may give fewer than 3 results.

## How to run
1. Open destination_recommender.ipynb in Google Colab.
2. Choose Runtime > Run all.
3. Answer the questions when they appear.
