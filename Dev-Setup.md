## System Requirements
### Preprocessing
* The system should ingest and process data from CDM main tables: MEASUREMENT, PERSON, CONCEPT, VISIT_OCCURRENCE, and MEASUREMENT_LOOKUP.
* The system should extract laboratory measures defined in the measurement_lookup table. 
* The system should handle missing values by using preprocessing strategies.
* The system should standardize values for comparability. 
* The system should detect and report any values that are implausible.
* The system should manage/delete duplicate records. 
* The system should generate features such as demographic records, measurement concepts, intervals, trends, and quality indicators.

### Machine Learning Model
* The system should support unsupervised anomaly detection per measurement concept.
* The system should compute and output a continuous anomaly score for each individual record.
* The system should produce a list of flagged records that are ready for review.  
* The system should provide multiple anomaly detection methods.

### Visualization and Reporting
* The system should produce visualizations of distributions per concept. 
* The system should produce scatterplots that compare values vs. context.
* The system should provide summaries of the tables/plots.
* The system should produce written summaries of the findings.

### Non-Functional Requirements
* The system should ensure anomaly detection is consistent.
* The system’s code should be well-documented so that other developers can modify it. 
* Visualizations need to be clear and accessible to technical and non-technical reviewers.  
* The system should avoid hardcoded credentials to ensure that data privacy standards are met.  
* Data quality checks should be performed. 
* The system should reproduce the same outputs when given the same inputs.