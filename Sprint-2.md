# Sprint 2 - Deliverable

## 1. BQs

### Type 2 - Direct user experience improvement

#### 1.  **Based on a user's academic information (university, degree, semester, etc), what materials might they require in the upcoming semester?**

#### 2.  **Based on a user's trading history, what other academic resources might they be interested in for the coming semester?**

### Type 3 - Features analysis

#### 1. What are the most common features in competitor apps that our platform lacks?

### Type 4 - Benefits from data

#### 1.  **Which courses or academic materials have the highest demand and can be targeted for affiliate marketing partnerships?**

#### 2.  **What are the demographics of our most active users taht can be targeted for affiliate marketing partnerships?**

## Architecture of Unshod

The Unishop architecture is meticulously designed to deliver a cutting-edge e-commerce platform capable of catering to a diverse user base across multiple devices. This architectural framework, rooted in a "Client-Server" style of architecture, offers a robust foundation that accommodates iOS devices developed in Swift and Android devices built with Flutter. The core of Unishop's server infrastructure is powered by GraphQL, leveraging cloud-based capabilities through Hasura, coupled with a PostgreSQL database hosted on Neon.tech. These architectural choices are underpinned by a rich tapestry of design patterns, tactics, and styles to ensure scalability, maintainability, security, and performance at the highest level.

In the realm of client-side architecture, Unishop implements a dual approach. For the Swift client, a Model-View-Controller (MVC) pattern is adopted, providing a clear separation of concerns and modularity. Key design patterns such as Singleton, Repository, MVVM (Model-View-ViewModel), and Dependency Injection further refine the architecture. In parallel, the Flutter client embraces the Business Logic Component (BLoC) pattern, fostering reactivity and maintainability. The implementation incorporates BLoC, Dependency Injection, Provider, and Clean Architecture patterns, all contributing to the client's exceptional performance and user experience.

Complementing these client-side endeavors, the GraphQL server, hosted on Hasura, wields a potent arsenal of design patterns and tactics. This includes GraphQL Schema Stitching, a Web Service Broker pattern, Repository pattern, and advanced caching strategies. Together, these components enable Unishop to efficiently handle a variety of request types, including REST and GraphQL queries, while optimizing data retrieval through intelligent caching mechanisms.

In this document, we delve deeper into the architectural intricacies of Unishop, exploring communication patterns, data flow, scalability strategies, security measures, deployment considerations, error handling, and resilience mechanisms. Our overarching aim is to provide an insightful and comprehensive view of the architectural decisions underpinning Unishop, setting the stage for a robust, scalable, and secure e-commerce ecosystem poised for growth and success.

### 1.	High-Level Architecture
![High-Level-Architecure](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/4741bd51-c4a4-432b-9795-93111b60cb0e)

Unishop adopts a "Client-Server" architectural style to accommodate multiple devices (iOS in Swift and Android in Flutter). The architecture emphasizes scalability and maintainability, and also we provide a pipe and filter architecture to understand and filter the request, no matter how those are being sent (in Json or XML) or if the request is missing something, we will be filtering request there, to prevent damage in the Back, graphQL server.