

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

<img width="2400" height="1388" alt="01_Dataset_Exploration" src="https://github.com/user-attachments/assets/342292b4-c036-417f-8fdd-ba93770db872" />


### 2. Passenger Satisfaction Drivers

<img width="2400" height="1388" alt="02_Key_Influencers" src="https://github.com/user-attachments/assets/e565acb5-9940-441b-93cf-4a4f276dedce" />



### 3. Winter Delay Threshold

<img width="2400" height="2256" alt="03_Linear_Regression" src="https://github.com/user-attachments/assets/039c5349-f1c3-4049-84bd-7649a24bdc3f" />



### 4. Airport Oversight Groups

<img width="2400" height="1818" alt="04_Airport_Clusters" src="https://github.com/user-attachments/assets/658f46f6-c10a-4700-ad71-f82310c99eb0" />



### 5. Delay Forecast and Anomalies

<img width="2400" height="1818" alt="05_Forecasting" src="https://github.com/user-attachments/assets/3afc905f-3dec-4064-9a73-0b73c914be3e" />



### 6. Flight Delay Predictions

<img width="2400" height="1818" alt="06_Flight_Prediction" src="https://github.com/user-attachments/assets/f33b769e-16e0-4ad5-8b74-b65ce8e1f7c3" />



### 7. Conclusions

<img width="2400" height="1818" alt="07_Conclusions" src="https://github.com/user-attachments/assets/29663b58-b8a6-4742-b203-d80219e2d156" />


## Project files

- [Project.pbix](./Project.pbix) — Open in Power BI Desktop to explore the seven report pages.
- [Source_Data.zip](./Source_Data.zip) — Contains the supplied flight, airport, airline, and prediction CSVs.

To refresh the report on another computer, extract the CSV files and review the file paths or folder parameters in Power BI Desktop before refreshing.

*Udacity portfolio project based on an aviation operations case study.*
