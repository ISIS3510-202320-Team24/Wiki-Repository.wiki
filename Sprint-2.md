# Sprint 2 - Deliverable

## 1. BQs

### Type 2 - Direct user experience improvement

1. Based on a user’s academic information (degree, semester), what materials might they require in the upcoming semester?

### Type 3 - Features analysis

1. What are the most common features in competitor apps that our platform lacks?

2. Which app feature has the lowest engagement among users?

### Type 4 - Benefits from data

1.  Which courses or academic materials have the highest demand and can be targeted for affiliate marketing partnerships?


## 2. Analytics pipeline (AP)

![WhatsApp Image 2023-11-08 at 10 36 58 AM](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/53950971/4706f433-5daa-45e1-934b-8295270fcf93)

To read it, we strongly suggest to open the image in a new tab

## 3. Architecture of Unshod

The Unishop architecture is meticulously designed to deliver a cutting-edge e-commerce platform capable of catering to a diverse user base across multiple devices. This architectural framework, rooted in a "Client-Server" style of architecture, offers a robust foundation that accommodates iOS devices developed in Swift and Android devices built with Flutter. The core of Unishop's server infrastructure is powered by GraphQL, leveraging cloud-based capabilities through Hasura, coupled with a PostgreSQL database hosted on Neon.tech. These architectural choices are underpinned by a rich tapestry of design patterns, tactics, and styles to ensure scalability, maintainability, security, and performance at the highest level.

In the realm of client-side architecture, Unishop implements a dual approach. For the Swift client, a Model-View-Controller (MVC) pattern is adopted, providing a clear separation of concerns and modularity. Key design patterns such as Singleton, Repository, MVVM (Model-View-ViewModel), and Dependency Injection further refine the architecture. In parallel, the Flutter client embraces the Business Logic Component (BLoC) pattern, fostering reactivity and maintainability. The implementation incorporates BLoC, Dependency Injection, Provider, and Clean Architecture patterns, all contributing to the client's exceptional performance and user experience.

Complementing these client-side endeavors, the GraphQL server, hosted on Hasura, wields a potent arsenal of design patterns and tactics. This includes GraphQL Schema Stitching, a Web Service Broker pattern, Repository pattern, and advanced caching strategies. Together, these components enable Unishop to efficiently handle a variety of request types, including REST and GraphQL queries, while optimizing data retrieval through intelligent caching mechanisms.

In this document, we delve deeper into the architectural intricacies of Unishop, exploring communication patterns, data flow, scalability strategies, security measures, deployment considerations, error handling, and resilience mechanisms. Our overarching aim is to provide an insightful and comprehensive view of the architectural decisions underpinning Unishop, setting the stage for a robust, scalable, and secure e-commerce ecosystem poised for growth and success.

### 1.	High-Level Architecture
![high-level](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/87c92baf-f711-43dd-8e05-3709fa7baa79)

Unishop adopts a "Client-Server" architectural style to accommodate multiple devices (iOS in Swift and Android in Flutter). The architecture emphasizes scalability and maintainability, and also we provide a pipe and filter architecture to understand and filter the request, no matter how those are being sent (in Json or XML) or if the request is missing something, we will be filtering requests there, to prevent damage in the Back, graphQL server.

### 2.	Client-Side Architecture (Swift and Flutter)

#### Swift Client
![ios drawio-2](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/b62b2d1e-b370-467d-9b4a-526835161691)

The Swift client leverages the Model-View-Controller (MVC) architectural pattern for the separation of concerns, ensuring modularity and testability.

Design and architectural Patterns and Tactics used in the app:

Design Patterns:
- Observer Pattern: Utilized to observe the alert service, providing real-time support in case an alert has been emitted.
- Singleton Pattern: Utilized for managing REST endpoints to maintain a single point of control.
- DAO Pattern: Utilized for model data in object to access it among the code.
- Repository Pattern: Organizes data access and encapsulates database interactions, promoting code reusability.

Architectural Patterns:
- MVVM (Model-View-View-Model) Pattern: Enhances the separation of UI logic and business logic.
- MVC Pattern: Enhances the separation of UI logic and business logic, among the final view and the controllers to retrieve info that will be displayed.
- Dependency Injection: Promotes flexibility and testability by allowing components to be easily replaced or modified.

#### Flutter Client
![andoid drawio](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/a25fc8e8-a327-4984-ad74-faf744b93b65)

The Flutter client follows the BLoC (Business Logic Component) architectural pattern, which encourages a reactive and highly maintainable codebase.
Design Patterns and Tactics:
- BLoC Pattern: Manages state and business logic, ensuring a clear separation of concerns.
- Dependency Injection: Enhances testability and enables the swapping of components seamlessly.
- Provider Pattern: Facilitates state management and data sharing across widgets.
- Clean Architecture: Separates the UI, application, and data layers, enhancing maintainability.

### 3.	GraphQL Server Architecture (Hasura)
![graphql drawio](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/ae822749-33cd-49b0-85ef-75386834bab1)


Hasura provides a powerful, serverless GraphQL platform with adaptability to new schemas and a way to retrieve information easily.
Design Patterns and Tactics, in the controller is being implemented caching services:
- GraphQL Schema Stitching: Combines multiple schemas for extensibility.
- Web Service Broker Pattern: Facilitates the interpretation of various request types, including REST and GraphQL queries, enhancing flexibility.
- Repository Pattern: Isolates data access and enforces a structured data retrieval process.
- Caching Strategies: Utilizes Hasura's caching system for optimizing frequently requested data.

### 4.	Data Flow
In the late model, we saw that the data flow is basically through an ORM, that retrieves the info from the DB, then we send the info through the server (GraphQL) as an object and finally we send a JSON as response to the client devices.

### 5.	Communication Patterns

We established a pipe and filter on the Server side, is this, the one that will retrieve the request and translate it, to a valid request, in this specific case, we are able to receive, XML, JSON or Rest requests to our Server, so basically we have 3 different types of communication enhancing portability, velocity and availability to any new requirement.

The communication patterns depict how data is efficiently exchanged between clients and the server. Unishop primarily relies on GraphQL queries and mutations for flexible data retrieval.

### 6.	Scalability and Performance Considerations

Unishop's architecture is designed to scale horizontally and handle a substantial user load. Key strategies include:
- Load Balancing: Distributes incoming traffic evenly to ensure optimal resource utilization.
- Caching: Utilizes Hasura's caching system and client-side caching to reduce server load.
- Microservices: Considers future decomposition into microservices for granular scalability.

### 7.	Security and Authentication
Security is a top priority in Unishop, and the following measures are implemented:
- JWT (JSON Web Token) Authentication: Securely identifies users and controls access to resources.
- Role-Based Access Control (RBAC): Restricts actions based on user roles.
- HTTPS: Ensures data transmission between clients and the server is encrypted.
- Rate Limiting: Prevents abuse and unauthorized access.

### 8.	Deployment Diagram
![despliegue](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/49ca090d-45cb-4836-8816-939762c282d1)


- This diagram illustrates the physical infrastructure where Unishop's components are deployed, including cloud providers and server instances.

### 9.	Error Handling and Resilience
Unishop prioritizes error handling and resilience:
- Graceful Degradation: The system gracefully handles failures and minimizes service disruptions.
- Monitoring and Alerting: Implements monitoring solutions to detect issues promptly, In this case those are implimented in our GraphQL, server side.
- Failover Mechanisms: Ensures continuity of service through redundancy and backups.

### 10.	Conclusion
In conclusion, Unishop's architecture incorporates industry best practices, design patterns, and tactics to deliver a robust, scalable, and secure e-commerce platform. The chosen architectural styles, such as MVC, BLoC, and GraphQL, provide clear separation of concerns and promote maintainability. The deployment strategies ensure high availability, while security measures protect user data. By considering scalability, performance, and resilience, Unishop is poised for growth and success.


## 7. List of implemented features (IF)

### iOS Features

a. **Sensor Feature:** We implemented a functionality of help alerts to protect our community and enhance the use of our platform. This works in the following way: Upon obtaining permission to access the user's location, a "Send HELP" button becomes available at the bottom of the ProfileView. Users can activate this alert in situations of danger, such as during a transaction with an unfamiliar (stranger) party. Once activated, the application computes the user's geolocation, utilizing their latitude and longitude, and transmits an alert to nearby users.

b. **Tailored Recommendations Feature:** On the home page, there's an option where users can view the product recommendations (in grid-form visualization) the platform has for them, based on their profile (degree and semester). This answers the BQ type 2 (Based on a user’s academic information (degree, semester), what materials might they require in the upcoming semester?)

c. **Context aware feature:** We consider the help button feature that uses the location capability of the user's device, the GPS of the mobile phone, to track their location in real time. This system takes advantage of geographic location of the user to send their longitude and latitude in the notification to other users, responding to the context in which a user is located, offering services based on the user's current situation.

d. **Smart Feature:** We consider the tailored recommendations feature as a smart feature, because we require to calculate through an algorithm, the suitable products for an specific user, based on it's personal information.

e. **Authentication function:** We consider a sign up where we ask the new user their name, username, cell phone number, email, password, their career, and to accept the terms and conditions, thus making a Post to the back with the information of the new user, so that when you go to the Login you can use the credentials by doing a Get to the back bringing the users who are registered, additionally we save all the user information except for the password in the local storage for in in the future make requests to the back in a more effective way to finally make a Post but with the credentials created previously to enter the application.

f. **External Services (backend connection) Features**: Besides authentication (which requires a backend connection), we've implemented many more features which require this communication. Firstly, on the home page of our application, we are making a **GET products** request in order to display the products in a grid-style way, sorted from recent to oldest, for users to visualize them. Second of all, we're making a **GET product by ID** request, in order to display it's information on the ProductDetailView. We're also doing a **POST product** when creating a product on the NewPostView. Lastly, as we stated previously, we're making a **POST alert and GET alerts** requests, in order to make the sensor-functionality work fine, this alerts are stored on a table, so it's easy to know the available or active alerts and in what time they where created at.

### Android Features

a. **Sensor Feature:** We used the phone camera to achieve this feature, and we used it in the New Post View, to allow he users to take a photo of the product they want to sell, so this is an important feature to our users. The image obtained will be send in the post request in a text that are the bytes that build the image.

b. **Tailored Recommendations (Type 2 Question Feature):** We implemented the same of iOS, but in Android with Flutter.

c. **Context aware feature:** The use of camera in the New Post View can be considered also as a Context aware feature because it can take photos from the real life, so technically it scans the context of the user and ables him to upload a photo of her/his product to sell.

d. **Smart Feature:** We implemented the same of iOS, but in Android with Flutter.

e. **Authentication function:** We consider a sign up where we ask the new user their name, username, cell phone number, email, password, their career, and to accept the terms and conditions, thus making a Post to the back with the information of the new user, so that when you go to the Login you can use the credentials by doing a Get to the back bringing the users who are registered, additionally we save all the user information except for the password in the local storage for in in the future make requests to the back in a more effective way to finally make a Post but with the credentials created previously to enter the application

f. **External Services (backend connection) Features**: We have implemented a view to show the products in a grid, and to retrieve and show the products, we used the Get Products request in the Home View. Also we implemented a List View with Cards to display the publications or posts from the user with the getPostUser request to retrieve the user posts. Since they are requests, we communicate to the backend with HTTP.

## 8. Ethics Video

[Ethics Video](https://drive.google.com/file/d/1nW96NlJgnbu0MXxQJy2ZGcdWz2V3ZCjp/view?usp=sharing)