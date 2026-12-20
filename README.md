# CS 360 – Mobile Architecture and Programming
## Event Tracker App – Project Three

**Developer:** DeQuanda G. Defoe

### 1. App Requirements and Goals

The Event Tracker app was developed to help users organize upcoming events, manage their schedules, and receive reminders. The application's primary requirements included account creation, login authentication, database storage, event management, and SMS notifications. My goal was to create a functional and user-friendly application that helps individuals stay organized and reduces the likelihood of missing important events.

### 2. User-Centered UI Design

The application included a login and account creation screen, an upcoming-events dashboard, an add-event screen, an event details screen, and SMS notification settings. These features work together to provide a complete event management experience.

I focused on consistent navigation, readable text, clearly labeled buttons, and straightforward layouts. The grid-based dashboard allowed users to view their upcoming events, while the event management features allowed them to add, edit, and delete information. My designs were successful because they prioritized simplicity, functionality, and ease of use without overwhelming users with unnecessary information.

### 3. Coding Approach and Development Strategies

I developed the application using Java, XML, SQLite, and Android Studio. I approached the coding process by breaking the project into smaller, manageable tasks. I established the user interface before implementing authentication, database functionality, event management, and notifications.

Developing and testing individual features helped me identify errors before integrating additional functionality. I can apply this incremental development strategy to future software projects to improve code organization, maintainability, and debugging efficiency.

### 4. Testing and Functionality

I tested the application using an Android emulator running Android 15. My testing included account creation, login authentication, adding and modifying events, deleting events, database persistence, and SMS permission handling.

I also used Android Studio's debugging tools and Logcat to identify issues and monitor application behavior. Although I confirmed that SMS reminder requests were submitted, actual receipt on another device was not verified. Testing was important because it allowed me to identify errors, evaluate how the features worked together, and verify that users could continue managing events even when SMS permissions were denied.

### 5. Innovation and Overcoming Challenges

One challenge I encountered was integrating SMS notifications without making them a requirement for using the application. I addressed this challenge by implementing permission handling that allowed users to accept or deny SMS access while maintaining the application's primary event management functionality.

I also encountered technical difficulties with the Android emulator and available storage. Working through these challenges strengthened my troubleshooting abilities and taught me the importance of adaptability throughout the development process.

### 6. Demonstration of Knowledge, Skills, and Experience

I believe I was particularly successful in developing the event management dashboard and integrating it with the SQLite database. This component demonstrated my understanding of database operations, user interface design, Java programming, and mobile application development.

The ability to create, view, update, and delete events while maintaining persistent data demonstrated how different components of an application can work together to meet user needs. Overall, this project strengthened my confidence in developing functional mobile applications and applying user-centered design principles to real-world software solutions.
