## UI Mockup
Unlike a standard software project, our end product will not include a user interface. Because the focus of this project is on developing and validating a machine learning model for anomaly detection, the final output will be analytical rather than visual. The system’s success will be evaluated based on the model’s accuracy and effectiveness in identifying irregular or implausible laboratory values within the NeuroBlu dataset.

Instead of a UI, our deliverables will consist of the trained anomaly detection model, performance metrics demonstrating its accuracy, and a remediation proposal outlining how flagged anomalies could be addressed to improve data quality. Visualizations generated through Python libraries will be used to support analysis and interpretation, but not as an interactive or user-facing interface.
## UML Component Diagram
![alt](https://github.com/alysoncollins/Holmusk_NeuroBlu_Project_Fall2025/blob/main/CS%20478%20-%20Software%20Dev/Component%20Diagram.jpg)
The UML Component Diagram illustrates the end-to-end data pipeline. It begins with raw data ingestion, followed by preprocessing, feature engineering, and anomaly modeling. The model outputs scores that feed into review and visualization components, with bidirectional feedback loops for iterative refinement. System management supports configuration and oversight throughout the process. This diagram is ideal for communicating system behavior across teams, especially when bridging data science, engineering, and clinical review workflows.

## UML Class Diagram
![alt](https://github.com/alysoncollins/Holmusk_NeuroBlu_Project_Fall2025/blob/main/CS%20478%20-%20Software%20Dev/Class%20Diagram.jpg)
The UML Class Diagram provides a structural view of the anomaly detection system’s architecture. It defines classes such as Person, Measurement, Concept, Preprocessor, FeatureEngineer, AnomalyModel, and Visualizer, each with their own attributes and methods. Relationships between classes are clearly mapped, including inheritance (e.g., IsolationForest as a subclass of AnomalyModel) and multiplicity (e.g., one person linked to many measurements). This diagram is essential for backend implementation, modular testing, and ensuring that the system is both scalable and logically sound.

## UML Use Case Diagram
![alt](https://github.com/alysoncollins/Holmusk_NeuroBlu_Project_Fall2025/blob/main/CS%20478%20-%20Software%20Dev/Use%20Case%20Diagram.jpg)
The UML Use Case Diagram outlines how different user roles interact with the system’s core functionalities. It features actors such as Data Engineer, Clinician, Visualization Dashboard, and System Admin, each connected to specific tasks like data preprocessing, feature generation, model training, anomaly review, and system auditing.