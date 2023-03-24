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

### Diagram Rationale
- Java team:

The Java team has opted for the Model-View-Controller (MVC) pattern in their software architecture diagram. The MVC pattern is a widely-used design pattern that separates the concerns of an application into three components: the model, the view, and the controller. The model represents the data and business logic of the application, the view represents the user interface, and the controller acts as the mediator between the two. By separating the concerns of the application in this way, the Java team has made their application more modular, maintainable, and scalable.

In addition, the Java team has implemented the Repository pattern to access Firebase, which provides a layer of abstraction between the database and the application. This allows for easy integration with other data sources in the future. The use of Data Transfer Objects (DTOs) ensures that the model is not tightly coupled to the database structure, making it easier to make changes to the database schema without affecting the application's code. Factories are also used to handle the construction of DTO and Model classes, providing an additional layer of abstraction and making it easy to add new data types to the application. Finally, the Java team has implemented the Singleton pattern to handle the Firebase instance, ensuring that there is only one instance of the database connection in the application and preventing conflicts

- Flutter team:

The Flutter team has decided to use the Model-View-ViewModel (MVVM) pattern with the Provider implementation for their software architecture diagram. The MVVM pattern is similar to the MVC pattern in that it separates the concerns of an application into three components: the model, the view, and the view model. However, in the MVVM pattern, the view model acts as an intermediary between the view and the model, which makes it easier to update the user interface in response to changes in the model. By using Provider, the Flutter team has also ensured that their application is reactive, meaning that the UI updates automatically when the underlying data changes.

As with the Java team's architecture, the Flutter team has implemented the Repository pattern to access Firebase, providing a layer of abstraction between the database and the application. DTOs are used to handle the data and ensure that the model is not tightly coupled to the database structure, and factories are used to handle the construction of DTO and Model classes, providing an additional layer of abstraction and making it easy to add new data types to the application. The Singleton pattern is used to handle the Firebase instance, ensuring that there is only one instance of the database connection in the application and preventing conflicts.

### Backend Services Rationale
Both the Java and Flutter teams have chosen Firebase as their backend service, which serves as the database for their applications. Firebase provides a number of features such as data storage, crash analytics, performance analytics, and authentication management. By using Firebase, both teams are able to easily store and retrieve data from the cloud, track application usage and performance, and manage user authentication without having to build these functionalities from scratch.

Furthermore, both teams have chosen to process their data using Google's BigQuery service. BigQuery is a fully-managed, serverless data warehouse that allows for easy querying of large datasets. By using BigQuery, both teams are able to analyze and extract insights from their data quickly and efficiently. Moreover, after the data is collected by BigQuery, it needs to be cleaned and preprocessed. To accomplish this, both teams are using Google's Data Prep service to easily clean, reshape, and combine all of the data provided. By using Data Prep, both teams are able to ensure that their data is properly formatted and ready for analysis in BigQuery.

Finally, both teams are using Google's Data Studio to display their data in a user-friendly way. By using Data Studio, both teams are able to easily create visualizations of their data that can be shared with others.

### Design Patterns Used
1. MVVM (Provider) and MVC
2. Repository
3. Singleton
4. DTO
5. Factory

## Personal Contributions and Implemented Features

### Flutter Team
#### Juan Andrés Romero
- Home View
- Stats view and features (Type 2 BQs display)
- Profile View
- BPM Monitor view and features
- Firebase Singleton implementation
- [Assigned issues](https://gitlab.com/ISIS3510_202310_Team24/flutter/-/issues/?sort=created_date&state=all&assignee_username%5B%5D=ElReyZero&first_page_size=20)
- [Merge requests](https://gitlab.com/ISIS3510_202310_Team24/flutter/-/merge_requests?scope=all&state=merged&assignee_username=ElReyZero)

#### Juan Sebastián Alegría
- Authentication view and features (Login/signup)
- List Events view
- Icon selection and importing
- User model, DTO and Repository implementation
- [Assigned issues](https://gitlab.com/ISIS3510_202310_Team24/flutter/-/issues/?sort=created_date&state=all&assignee_username%5B%5D=zejiran&first_page_size=20)
- [Merge requests](https://gitlab.com/ISIS3510_202310_Team24/flutter/-/merge_requests?scope=all&state=merged&assignee_username=zejiran)

#### Luis Castro
- Create Event view and features
- Event details view and features
- Event model, DTO and Repository implementation
- [Assigned issues](https://gitlab.com/ISIS3510_202310_Team24/flutter/-/issues/?sort=created_date&state=all&assignee_username%5B%5D=ld.castro&first_page_size=20)
- [Merge requests](https://gitlab.com/ISIS3510_202310_Team24/flutter/-/merge_requests?scope=all&state=merged&assignee_username=ld.castro)

### Java team

## Ethics Video