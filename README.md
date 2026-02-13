## Project Overview
This project aims to predict the primary contributory cause of a car accident using City of Chicago crash, vehicle, and people data. The goal is to extract patterns and deliver actionable insights to the Vehicle Safety Board and City of Chicago to improve road safety.

## Business Objectives
- Predict `prim_contributory_cause` for reported crashes to identify actionable causes and high‑risk scenarios.
- Provide interpretable feature insights to prioritize safety interventions.
- Recommend time- and location-specific measures to reduce injuries and fatalities.

## Data Understanding
The analysis combines three City of Chicago datasets (joined by `crash_record_id`) to create a crash-level dataset enriched with vehicle and person attributes.

### Data Sources and Datasets
1. Vehicles dataset — https://data.cityofchicago.org/resource/68nd-jvt3.csv
   - Vehicle-level records for each crash (unit type, contributing factors, vehicle role).
2. Crashes dataset — https://data.cityofchicago.org/resource/85ca-t3if.csv
   - Crash-level information and the target variable `prim_contributory_cause`.
3. People dataset — https://data.cityofchicago.org/resource/u6pd-qa9d.csv
   - Person-level details (injury severity, role, age where available).

### Datasets Used in Analysis
- `crashes_df` (crash-level, includes `prim_contributory_cause`)
- `vehicle_df` (vehicle-level, aggregated to crash-level features)
- `people_df` (person-level, aggregated to crash-level features)

### Exploratory Data Analysis (EDA)
- Data dimensions and column overview for all three datasets.
- Target analysis: distribution, unique values, and missingness of `prim_contributory_cause`.
- Missing value audit and percentage missing per column.
- Aggregation: number of vehicles and people per crash joined into a crash-level table.
- Feature distributions for key predictors (weather, lighting, traffic control, crash type, time of day).
- Class imbalance assessment and filtering strategy for rare classes (min samples threshold).

### Key Pillars
- Accident Cause Analysis — understand and model `prim_contributory_cause`.
- Environmental Factors — weather, lighting, road surface, traffic control.
- Temporal Patterns — crash hour, day of week, month/seasonality.
- Crash Characteristics — crash type, severity, injury counts, number of units.
- Feature Importance & Interpretability — identify predictive features to inform interventions.
## 1. Business understanding
This project aims to predict the primary contributory cause of a car crash using City of Chicago crash, vehicle, and people data to guide targeted safety interventions:

* Problem:  Predict prim_contributory_cause for reported crashes to identify actionable causes and high‑risk scenarios.

* Stakeholders: Vehicle Safety Board, City of Chicago (DOT), Chicago Police Department, urban planners, road-safety NGOs, and the travelling public.

* Primary Questions: Which causes are most common? Which environmental, temporal, and vehicle/person factors increase specific causes? Where and when should interventions be prioritized?

* Success Metrics: Model performance (accuracy, precision, recall, F1) for priority classes; reduction in "UNABLE TO DETERMINE" through data improvements; number of high-risk scenarios identified for intervention; interpretability of top predictive features.

* Scope & Constraints: Uses reported crashes within CPD jurisdiction; results limited by missing/ambiguous prim_contributory_cause, class imbalance, and reporting biases; privacy-preserving outputs only (no personal identifiers).

* Key Risks & Assumptions: Assumes crash timestamps and crash_record_id joins are valid; risk of biased conclusions from underreported crash types; mitigation includes validation, resampling, and domain expert review.

* Deliverables: cleaned & merged dataset, EDA summary, trained model(s) with evaluation, feature‑importance analysis, visualizations, and prioritized, evidence‑based recommendations for interventions.

### 1.1Business Objectives
This project needs insights to:
- Predict the primary contributory cause of car accidents.
- Help the Vehicle Safety Board reduce traffic accidents.
- Identify patterns in accident causes based on vehicle, people, and road condition data.
- Provide insights to the City of Chicago for traffic safety improvements.
## 2. Data Understanding
The dataset used for this project combines information from multiple sources, each offering unique and complementary insights into the chicago car crash project. Below is a breakdown of the data sources used and the specific datasets obtained from each.

###  2.1 Data Sources and Datasets
we used data from the chicago data portal in the transportation section:
1. The vehicles dataset
- URL(https://data.cityofchicago.org/resource/68nd-jvt3.csv)
Vehicles information includes motor vehicle and non-motor vehicle modes of transportation, such as bicycles and pedestrians. Each mode of transportation involved in a crash. Each vehicle, each pedestrian, each motorcyclist, and each bicyclist is considered an independent unit that can have a trajectory separate from the other units.

2. The crashes dataset
- URL(https://data.cityofchicago.org/resource/85ca-t3if.csv)
Crash data shows information about each traffic crash on city streets within the City of Chicago limits and under the jurisdiction of Chicago Police Department (CPD)

3. The people dataset
- URL(https://data.cityofchicago.org/resource/u6pd-qa9d.csv)
This data contains information about people involved in a crash and if any injuries were sustained. Each record corresponds to an occupant in a vehicle listed in the Crash dataset. Some people involved in a crash may not have been an occupant in a motor vehicle, but may have been a pedestrian, bicyclist, or using another non-motor vehicle mode of transportation.

### 2.2 Exploratory Data Analysis (EDA)
EDA Activities in Code Cells:

1. Data Dimensions & Structure

- Vehicle, Crashes, and People dataset shapes
- Column listings for each dataset

2. Target Variable Analysis
- Primary contributory cause distribution (top 15 causes)
- Unique values and missing values count

3. Missing Value Analysis
- Null count per column with percentages
- Data type identification

4. Data Merging & Aggregation
- Number of vehicles per crash
- Number of people per crash
- Class distribution analysis

5. Feature Selection
- Selected 21 features relevant to predicting accident causes
- Handled missing values for categorical and numeric features

6. Data Preprocessing
- Label encoding for categorical features
- Feature and target variable preparation
- Filtering rare classes (keeping classes with 5+ samples)


### 2.3 key pillars:
1. Accident cause analysis - understanding the primary cause.
2. Environmental factors - weather, lighting, road conditions, traffic control.
3. Temporal patterns - time of day, day of week, seasonal trends.
4. Crash characteristics - crash type, severity, injuries, vehicle count.
5. Feature importance - indentify which factors best predict accident causes.

## Model Improvements and Next Steps

### Current Model Limitations:
1. **Class Imbalance**: The "UNABLE TO DETERMINE" class dominates (43.8% of data), leading the model to default to this prediction
2. **Moderate Accuracy**: 44.85% accuracy reflects the difficulty of the multi-class problem with limited distinguishing features
3. **Data Quality**: Missing or unclear primary cause information in raw data

### Suggested Improvements:
1. **Handle Class Imbalance**:
   - Use SMOTE (Synthetic Minority Over-sampling Technique)
   - Apply class weights in the model
   - Consider collecting more data for minority classes

2. **Feature Engineering**:
   - Extract additional features from timestamps (season, holidays, rush hour)
   - Create interaction features between location and time
   - Incorporate weather severity levels
   - Add road infrastructure information

3. **Collect Additional Data**:
   - Add contributing factors from police reports
   - Include vehicle type and age information
   - Incorporate driver age/experience data (from people dataset)
   - Add detailed road condition measurements

4. **Model Enhancements**:
   - Try XGBoost or LightGBM for potentially better performance
   - Use ensemble methods combining multiple models
   - Implement hierarchical classification (group similar causes first)
   - Use techniques like focal loss to handle class imbalance

5. **Domain Expertise**:
   - Consult with traffic safety experts for feature selection
   - Use domain knowledge to create meaningful feature categories