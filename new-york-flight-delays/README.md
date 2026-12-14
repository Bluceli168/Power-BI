# New York Flight Delays & Passenger Satisfaction | Power BI

**Power BI · Key Influencers · Linear Regression · Forecasting · Anomaly Detection**

## Project overview

An aviation oversight agency needs to improve departure reliability and passenger satisfaction at New York State airports. This Power BI project uses 2021 commercial departures from New York State, along with airport and airline data, to assess performance and support operational and passenger decisions.

- **Passenger experience:** Measure average take-off delay and passenger satisfaction, identify the strongest factor associated with satisfaction, and estimate the average take-off delay consistent with a winter satisfaction target of **6.1**.
- **Airport oversight:** Compare geographic and annual passenger-volume groupings for **four offices** conducting weekly site visits, with a maximum of **five airports per office**.
- **Delay trends and forecasting:** Describe the 2021 pattern, forecast daily delayed-flight counts for January 2022, and flag unusually high and low dates for follow-up.
- **Passenger booking:** Explain the outputs of the provided delay-prediction model and rank the **three lowest-risk options** for passengers travelling from New York City to Florida during the week of the 6 January 2022 event.

## Analysis approach

I combined 2021 flight records, airport and airline reference data, and a separate set of provided flight predictions in Power BI. I used Key Influencers to explore associations, a winter linear regression to estimate a delay threshold, maps to compare office groupings, and a time series to forecast daily delays and flag anomalies.

## Key findings

- **Passenger experience:** Across **464,996 departures**, the average take-off delay was **20.78 minutes** and the average satisfaction score was **5.62**. Flight status had the strongest association with satisfaction. On-time flights averaged **6.28**, compared with **5.14** for delayed flights.
- **Winter service target:** The regression estimated a satisfaction score of **6.106** at an average take-off delay of **16.6 minutes**, meeting the **6.1** target in the model.
- **Airport oversight:** Geographic grouping assigned all **13 airports** to the four offices in groups of **2, 3, 4 and 4**. The passenger-volume grouping also met the five-airport cap. Geographic grouping was recommended to simplify weekly site visits.
- **Delay patterns:** Daily delays showed recurring peaks and dips in 2021, and the January 2022 forecast projected continued daily fluctuations. At **65% sensitivity**, Power BI flagged **15 anomalous dates**. Delays exceeded the expected range on March 22 (**958**) and fell below it on March 30 (**614**).
- **Booking risk:** Airline category was the strongest factor associated with the provided delay probabilities. The three lowest-risk records each had a **37.0%** predicted probability of delay.

| Date | Departure airport | Airline category | Scheduled departure hour | Predicted delay |
| --- | --- | --- | --- | --- |
| 5 Jan 2022 | JFK | Airline0 | 00:00-00:59 | 37.0% |
| 6 Jan 2022 | ISP | Airline2 | 00:00-00:59 | 37.0% |
| 6 Jan 2022 | JFK | Airline2 | 00:00-00:59 | 37.0% |

## Business recommendations

- **Improve winter service.** Use **16.6 minutes** as a model-based benchmark for monitoring winter take-off delays, then validate the relationship against subsequent satisfaction data.
- **Organise oversight geographically.** Group nearby airports under the same office and use annual passenger volume to prioritise visits within each region.
- **Investigate anomalous days.** Review airport-level records, weather and operational logs for the flagged dates before deciding which interventions to test.
- **Support booking decisions.** Present the three tied options with their predicted risk so passengers can weigh airport access and departure time.

## Dashboard previews

### 1. Dataset Exploration

<!-- Attach 01_Dataset_Exploration.png here. -->

### 2. Passenger Satisfaction Drivers

<!-- Attach 02_Key_Influencers.png here. -->

### 3. Winter Delay Threshold

<!-- Attach 03_Linear_Regression.png here. -->

### 4. Airport Oversight Groups

<!-- Attach 04_Airport_Clusters.png here. -->

### 5. Delay Forecast and Anomalies

<!-- Attach 05_Forecasting.png here. -->

### 6. Flight Delay Predictions

<!-- Attach 06_Flight_Prediction.png here. -->

### 7. Conclusions

<!-- Attach 07_Conclusions.png here. -->

## Project files

- [Project.pbix](./Project.pbix) — Open in Power BI Desktop to explore the seven report pages.
- [Source_Data.zip](./Source_Data.zip) — Contains the supplied flight, airport, airline, and prediction CSVs.

To refresh the report on another computer, extract the CSV files and review the file paths or folder parameters in Power BI Desktop before refreshing.

*Udacity portfolio project based on an aviation operations case study.*
