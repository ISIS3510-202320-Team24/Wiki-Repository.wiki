# Sprint 3 - Deliverable




## List of implemented functionalities and design detail that were implemented for this sprint.

### a. iOS Features

a. **Sensor Feature:** We implemented a functionality of help alerts to protect our community and enhance the use of our platform. This works in the following way: Upon obtaining permission to access the user's location, a "Send HELP" button becomes available at the bottom of the ProfileView. Users can activate this alert in situations of danger, such as during a transaction with an unfamiliar (stranger) party. Once activated, the application computes the user's geolocation, utilizing their latitude and longitude, and transmits an alert to nearby users.

b. **Tailored Recommendations Feature:** On the home page, there's an option where users can view the product recommendations (in grid-form visualization) the platform has for them, based on their profile (degree and semester). This answers the BQ type 2 (Based on a user’s academic information (degree, semester), what materials might they require in the upcoming semester?)

c. **Context aware feature:** We consider the help button feature that uses the location capability of the user's device, the GPS of the mobile phone, to track their location in real time. This system takes advantage of geographic location of the user to send their longitude and latitude in the notification to other users, responding to the context in which a user is located, offering services based on the user's current situation.

d. **Smart Feature:** We consider the tailored recommendations feature as a smart feature, because we require to calculate through an algorithm, the suitable products for an specific user, based on it's personal information.

e. **Authentication function:** We consider a sign up where we ask the new user their name, username, cell phone number, email, password, their career, and to accept the terms and conditions, thus making a Post to the back with the information of the new user, so that when you go to the Login you can use the credentials by doing a Get to the back bringing the users who are registered, additionally we save all the user information except for the password in the local storage for in in the future make requests to the back in a more effective way to finally make a Post but with the credentials created previously to enter the application.

f. **External Services (backend connection) Features**: Besides authentication (which requires a backend connection), we've implemented many more features which require this communication. Firstly, on the home page of our application, we are making a **GET products** request in order to display the products in a grid-style way, sorted from recent to oldest, for users to visualize them. Second of all, we're making a **GET product by ID** request, in order to display it's information on the ProductDetailView. We're also doing a **POST product** when creating a product on the NewPostView. Lastly, as we stated previously, we're making a **POST alert and GET alerts** requests, in order to make the sensor-functionality work fine, this alerts are stored on a table, so it's easy to know the available or active alerts and in what time they where created at.

### a. Android Features

a. **Sensor Feature:** We used the phone camera to achieve this feature, and we used it in the New Post View, to allow he users to take a photo of the product they want to sell, so this is an important feature to our users. The image obtained will be send in the post request in a text that are the bytes that build the image.

b. **Tailored Recommendations (Type 2 Question Feature):** We implemented the same of iOS, but in Android with Flutter.

c. **Context aware feature:** The use of camera in the New Post View can be considered also as a Context aware feature because it can take photos from the real life, so technically it scans the context of the user and ables him to upload a photo of her/his product to sell.

d. **Smart Feature:** We implemented the same of iOS, but in Android with Flutter.

e. **Authentication function:** We consider a sign up where we ask the new user their name, username, cell phone number, email, password, their career, and to accept the terms and conditions, thus making a Post to the back with the information of the new user, so that when you go to the Login you can use the credentials by doing a Get to the back bringing the users who are registered, additionally we save all the user information except for the password in the local storage for in in the future make requests to the back in a more effective way to finally make a Post but with the credentials created previously to enter the application

f. **External Services (backend connection) Features**: We have implemented a view to show the products in a grid, and to retrieve and show the products, we used the Get Products request in the Home View. Also we implemented a List View with Cards to display the publications or posts from the user with the getPostUser request to retrieve the user posts. Since they are requests, we communicate to the backend with HTTP.

### b. Android BQs

#### Type 3 - Features Analysis

1. What is the predominant time interval during which users tend to create and post product listings most frequently?

#### Type 5 or * 
 
1. What are the most and less favorite products of the users? Type 5 or *

### b. iOS BQs

#### Type 4

1. Which courses or academic materials have the highest demand and can be targeted for affiliate marketing partnerships?

2. Over the past quarter, how often has the "Listing Feature" for academic materials been utilized compared to previous quarters?

#### Type 5 or * 

1. Considering our primary revenue is from transaction fees, are there certain times of the year (e.g., semester starts, exam periods) when transaction volumes peak?

### c. Android Eventual Connectivity strategies.
### c. iOS Eventual Connectivity strategies.
### d. Android Local Storage Strategy
### d. iOS Local Storage Strategy
### e. Android multi-threading Strategy
### e. iOS multi-threading Strategy
### f. Android Caching Strategy
### f. iOS Caching Strategy
