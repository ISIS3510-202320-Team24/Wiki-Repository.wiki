# Sprint 2 - Deliverable

## 1. BQs

### Type 2 - Direct user experience improvement

1. Based on a user’s academic information (degree, semester), what materials might they require in the upcoming semester?

### Type 3 - Features analysis

1. What are the most common features in competitor apps that our platform lacks?

### Type 4 - Benefits from data

1.  Which courses or academic materials have the highest demand and can be targeted for affiliate marketing partnerships?

2.  What are the demographics of our most active users taht can be targeted for affiliate marketing partnerships?

## 2. Analytics pipeline (AP)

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

The Swift client leverages the Model-View-Controller (MVC) architectural pattern for separation of concerns, ensuring modularity and testability.

Design Patterns and Tactics used in the app:
- Singleton Pattern: Utilized for managing REST endpoints to maintain a single point of control.
- Repository Pattern: Organizes data access and encapsulates database interactions, promoting code reusability.
- MVVM (Model-View-ViewModel) Pattern: Enhances the separation of UI logic and business logic.
- Dependency Injection: Promotes flexibility and testability by allowing components to be easily replaced or modified.

#### Flutter Client
![andoid drawio](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/a25fc8e8-a327-4984-ad74-faf744b93b65)


The Flutter client follows the BLoC (Business Logic Component) architectural pattern, which encourages a reactive and highly maintainable codebase.
Design Patterns and Tactics:
- BLoC Pattern: Manages state and business logic, ensuring a clear separation of concerns.
- Dependency Injection: Enhances testability and enables the swapping of components seamlessly.
- Provider Pattern: Facilitates state management and data sharing across widgets.
- Clean Architecture: Separates the UI, application, and data layers, enhancing maintainability.

## 7. List of implemented features (IF)
