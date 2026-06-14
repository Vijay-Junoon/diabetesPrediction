# DIABETES:

- A condition where the human body is not able to produce enough insulin, or not able to effectively use the insulin it produces, leading to increased levels of glucose in the bloodstream.
- Insulin is hormone which is produced by the pancreas.
- In simple terms, insulin helps the glucose to enter the cell. Without it, the glucose remains in the blood stream.

## Types of diabetes:

### Type 1 Diabetes:

- Immune system attacks the beta cells that generates the insulin.
- It develops early in life.
- Insulin injections are required.
- Cannot be prevented (currenty)

### Type 2 Diabetes:

- Here, the cells become resistant to insulin. As a chain reaction, pancreas produces more insulain and after a point of time, rate of production decreases.
- This is called insulin resistance.
- Risk Factors:
  - Obesity
  - Increasing Age
  - Family History
- (This is the Diabetes we are likely targeting)

### Gestational Diabetes:

- Occurs during pregnancy
- Pregnancy hormones reduce the effectiveness of insulin, leads to higher blood glucose.

# Datasets Studied

## Pima Indians Diabetes Database

- Number of times pregnant
- Plasma glucose concentration a 2 hours in an oral glucose tolerance test
- Diastolic blood pressure (mm Hg)
- Triceps skin fold thickness (mm)
- 2-Hour serum insulin (mu U/ml)
- Body mass index (weight in kg/(height in m)^2)
- Diabetes pedigree function
- Age (years)
- Class variable (0 or 1)

## Diabetes - Type 2

- **stab.glu (Stable Glucose)**: Fasting glucose levels; Directly Proportional
- **glyhb (Glycated Hemoglobin)**: Average blood glucose over 2-3 months; Directly Proportional

### Lipid Profile Features

- chol (Total Cholesterol): Directly Proportional
- hdl (High density Lipoprotein): Directly Proportional
- ratio (Total Cholesterol / HDL)

### Body Composition Features

- weight
- height
- waist
- hip
- waist to hip ratio

### First BP Measurement

- bp.1s (Systolic BP)
- bp.1d (Diastolic BP)

### Second BP Measurement

- bp.2s (Systolic BP)
- bp.2d (Diastolic BP)

### Demographic Features

- age
- gender
- location
- frame
- time.ppn (Time postprandial)

# Architecture of the Project

## Data

- Data cleaning - imputing values
- Feature Engineering - ex: BMI from weight, height is a better feature for diabetes
- Store - store this processed data in a database (postgresql)

## Machine Learning Layer

- Models to be tested: Logistic Regression, XGBoos, RandomForest, ANN
- Predict Risk Score
- Compute contributions of each feature using LIME
- best performing model would be stored as a pickel file.

## AGENTIC AI LAYER

### Risk Assessment Layer

- Augment patient risk score along with LIME results inorder to get an insight on risk factors.

### Knowledge Agent

- Detailed insights using existing guidelines and diabetes related pdfs and research work.
- RAG can be used for this.
- Example: https://www.icmr.gov.in/icmrobject/uploads/STWs/1726567245_diabetes_mellitus_type_2.pdf
- All data can be stored in a vector database such as VectorDB

### Advisory Agent

- Let's say that the risk score is below the threshold level.
- Even though the agent could specify a few features to be observed which could lead to a potential diabetes case in the future.

## DASHBOARD

- Patient selection - Patient ID (Primary Key)
- Display:
  - Current risk score
  - Insights
  - Based on historical data of the same patient, we can display graphs.

# n8n Integration

### Schedule Trigger to run the pipeline:

- For POC, we could either run the node manually, or set a timer. Let's say - at 10 AM we run the pipeline everyday.

### Fetch medical records:

- From the database, it retreives all patient records wherein the 'status' status is 'pending'

### ML:

- Here we can make an API call to our ML Model inorder to run the prediction part of the pipeline.
- Also includes contribution factors.

### LLM Calls:

- A choice we have to make is that - do we have to make an LLM call if the risk score if below the threshold level.
- For example - if risk score if > 0.5, then definitely, we'll make an LLM call. But what is the risk score is less than 0.5?
- LLM call for risk agent
- LLM call for knowledge agent
- LLM call for advisory agent

### Generate Report:

- The report includes the medical data collected from the database, along with the augmented features such as risk score and other insights as well.
- Store this report in the database and mark the status as 'completed'

### Dashboard:

- User selects a patient ID.
- Agent retreives the data from the database.
- All data is presented neatly, along with visualizations if necessary.
- For POC, streamlit would be a good choice since it offers smooth integration with dataframes and matplotlib for graphs.
