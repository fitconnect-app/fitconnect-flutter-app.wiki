# Main Page for the Sprint 2 Wiki

This is the main wiki page for the Sprint 2 development by the Team 24. Here you will find a directory that links to all the microsprints and the Sprint 2 Activity Deliverable.

### Sprint 2 Microsprints
- [MS6](https://gitlab.com/ISIS3510_202310_Team24/wiki/-/wikis/Sprint-2/MS6)
- [MS7](https://gitlab.com/ISIS3510_202310_Team24/wiki/-/wikis/Sprint-2/MS7)

# Sprint 2 Deliverable
## Implemented Business Questions
### Type 1

- _Which are the local features that take the longest time to execute compared to the average execution time? Which part in the code is causing this performance impact?_
- _How many times has the app crashed over the past week? Which elements are causing the crashes?_

### Type 2

- _Which are the most searched/played sports by the user per week?_ This can help us recommend better information regarding exercises and food to eat during/after playing the sport.
- _What are the most frequent hours in which the user attends or creates events?_ Recommend existing matches to the user based on their history of played matches.
- _How many hours has the user practiced a specific sport during the week?_ This information is used for the functionalities of personal statistics, achievements and university ranking, there will be an achievement that is the star of the week by sport, and the user will also be notified if they have lost the ranking podium so that they can continue practicing the sport.

## Analytics Pipeline
To ensure a fast and reliable backend system for our app, we decided to use Firebase and its services as our primary set of tools. By using Firestore, Firebase Analytics, Firebase Crashlytics and Firebase performance within our analysis pipeline, we can track user behavior in real-time, monitor custom events specific to our app, and receive detailed crash and performance reports. Additionally, with the scalability of Firebase, we can trust that it will handle the large volume of data our app generates. With that in mind, we propose the following design for our analytics pipeline:


![image](uploads/32983338fa67866df33aa60836d3e07c/image.png)
For this pipeline we propose 4 main layers that will handle the data collected:

- **Data Source:** In this case, the data source are our mobile app users. Data is sent from the app usage, which can include a wide range of data points such as user behavior, user demographics, user preferences, performance and analytics metrics and more.
- **Data Storage:** The data is stored in Firebase's Firestore, which is a cloud-hosted NoSQL database. The data is collected through Firebase Analytics, Crashlytics, and Performance, which are all part of the Firebase platform. Firebase Analytics collects usage and event data, Crashlytics collects data about app crashes and errors, and Performance collects data about app performance.
- **Data Processing:** Data is then gathered by BigQuery, which is a cloud-based data warehousing and processing platform. BigQuery is used to process and analyze large datasets, and it integrates with many different data sources. In this case, BigQuery is used to process the data from Firebase and prepare it for analysis. Google Data Prep is also used for data processing, which is a data preparation tool that helps clean and transform data for analysis.
- **Data Visualization:** The final layer in the analytics pipeline is data visualization, which is where the data is presented to an analytics user. In this case, the data is presented via Google Data Studio, which is a data visualization tool that allows us to create interactive dashboards and reports. Data Studio integrates with many different data sources, including BigQuery, making it a great choice for visualizing data from this analytics pipeline.

## Components Diagram

### Java
![image](uploads/dd093412a91459a2a1e7307eaf3b521a/image.png)

### Flutter
![image](uploads/2f20f97e733cad11e63e282ab680b5fd/image.png)

### Architecture Patterns
Overall we used the MVVM (Provider) Pattern for working in flutter, while the Java team worked with an MVC architecture.

### Design Patterns
1. MVVM (Provider) and MVC
2. Repository
3. Singleton
4. DTO
5. Factory

## Implemented Features
1. Authentication (Login and Signup)
2. List Events
3. Create Event
5. Profile view
4. BPM Heart Monitor (Flutter)

## Ethics Video