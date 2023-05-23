# Sprint 4 Deliverable

## GitLab Repositories

- [Flutter](https://gitlab.com/ISIS3510_202310_Team24/flutter/)
- [Java](https://gitlab.com/ISIS3510_202310_Team24/android-java/)

## Ethics Video

In this [YouTube link]() you can check our ethical reflection about this sprint.

## App's Value Proposition

The value proposition of our mobile app is to provide Uniandes students with a convenient and efficient platform to connect with like-minded individuals, overcome barriers to practicing sports, and engage in regular physical activity. The implemented features, business questions, revenue model, and collected data contribute to the overall value proposition in the following ways:

1. Addressing the Problem:
The app addresses the problem of "Difficulties finding people to practice a sport" by offering a solution that connects users with others who share similar interests. The implemented features such as Home View, List Events view, and Create Event view facilitate easy and efficient interaction between users, allowing them to find sports partners, organize events, and join existing activities. By providing a platform for users to connect, the app helps overcome social barriers and enables users to engage in physical activities more readily.

2. Convenience and Efficiency:
The app offers a range of features to enhance convenience and efficiency for users. The Home View provides a centralized dashboard where users can access various tools and information, making it easier to navigate the app and find relevant content. The Profile View allows users to customize their preferences and display their sports interests, facilitating targeted connections with like-minded individuals. The List Events view and Create Event view enable users to explore and schedule activities conveniently, streamlining the process of finding and organizing sports events.

3. Data-Driven Insights:
The implementation of business questions allows the app to gather relevant data about user preferences, sports distribution, and desired features. By analyzing the distribution of users per sport, the app can provide insights into popular sports and tailor its offerings accordingly. The most used feature analysis helps identify the app's key functionality and optimize its user experience. Understanding the most requested or desired features by users looking for sports partners allows the app to prioritize and enhance those features to meet user expectations. Identifying sports highly requested by users but not yet available in the app can guide future expansion plans. Additionally, monitoring the success rate of event creators in bringing the expected number of participants helps ensure the reliability and quality of organized activities.

4. Revenue Model:
The proposed freemium subscription-based revenue model provides users with a free version of the app that offers essential features, while premium features are available through a subscription fee. This model allows users to access basic functionality without barriers, while generating revenue from those who desire additional benefits and personalized recommendations. The revenue generated through sponsorships or partnerships with local sports centers and related companies further supports the sustainability and growth of the app.

5. Target Audience and Device Compatibility:
The collected data on the distribution of devices and target users using the app provides insights into the user demographics and preferences. Understanding the devices used by the target audience helps optimize the app's compatibility and user experience across various platforms. Additionally, knowing the interests and preferences of the app's users enables effective targeting of marketing campaigns and potential partnerships.

In summary, the app's value proposition lies in its ability to connect Uniandes students with like-minded individuals, overcome barriers to practicing sports, and foster a sense of community. The implemented features, business questions, revenue model, and collected data contribute to the app's convenience, efficiency, personalization, data-driven insights, and revenue generation, ultimately addressing the problem of difficulties in finding people to practice a sport and promoting improved physical and mental health among users.

## Profiling and Micro Optimizations implemented in the apps
### Flutter Team

### Java Team

## Implemented Functionalities per Team Member

### Flutter Team

#### Juan Andrés Romero

##### Sprint 2

- Home View
- Stats view and features (Type 2 BQs display)
- Profile View
- BPM Monitor view and features
- Firebase Singleton implementation
- Leave event feature
- [Assigned issues](https://gitlab.com/ISIS3510_202310_Team24/flutter/-/issues/?sort=created_date&state=all&assignee_username%5B%5D=ElReyZero&first_page_size=20&milestone_title=Sprint%202)
- [Merge requests](https://gitlab.com/ISIS3510_202310_Team24/flutter/-/merge_requests?scope=all&state=merged&assignee_username=ElReyZero&milestone_title=Sprint%202)

##### Sprint 3
 - BPM Measurement feature (now the BPM data is stored locally in Realm)
 - Settings View (Settings are stored in Shared Preferences)
 - RealmDB Cleanup feature (Isolates)
- [Assigned issues](https://gitlab.com/ISIS3510_202310_Team24/flutter/-/issues/?sort=created_date&state=all&assignee_username%5B%5D=ElReyZero&first_page_size=20&milestone_title=Sprint%203)
- [Merge requests](https://gitlab.com/ISIS3510_202310_Team24/flutter/-/merge_requests?scope=all&state=merged&assignee_username=ElReyZero&milestone_title=Sprint%203)

- **Business Question Implemented:**\
  **_What is the distribution of users per sport? (Type 4)_**

  This business question was implemented via GCP Cloud Functions and displayed in a Google Data Studio dashboard:
  - Cloud Functions source code: https://gitlab.com/ISIS3510_202310_Team24/Analytics_Engine/-/blob/main/functions/src/index.ts

##### Sprint 4
- **New:** Exercise List View (using a custom manager from Flutter Cache Manager to cache)
- **New:** Exercise filtering and latest exercises stored (usage of shared preferences to handle filtering)
- [Assigned issues](https://gitlab.com/ISIS3510_202310_Team24/flutter/-/issues/?sort=created_date&state=all&assignee_username%5B%5D=ElReyZero&first_page_size=20&milestone_title=Sprint%204)
- [Merge requests](https://gitlab.com/ISIS3510_202310_Team24/flutter/-/merge_requests?scope=all&state=merged&assignee_username=ElReyZero&milestone_title=Sprint%204)

- **Business Question Implemented:**\
  **_What is the distribution of devices and target users that use our app? (Which kind of people are interested in looking for sports and which devices do they use) (Type 4)_**

This business question was implemented via Firebase Analytics, data collected in BigQuery and displayed in a Google Data Studio dashboard:

- **Google Data Studio Dashboard:**

    ![image](){width="800"}

    Link to the dashboard: 
