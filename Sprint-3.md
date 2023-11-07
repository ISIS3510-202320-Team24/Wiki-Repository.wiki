# Sprint 3 - Deliverable




## List of implemented functionalities and design detail that were implemented for this sprint.

### a. iOS Features

- **Authentication** : This feature allows users to securely log in to the marketplace app using their credentials, such as a username and password.
- **Registration** :  Users can create a new account on the platform by providing their personal information.
- **List All products** : Users can browse and view a comprehensive list of all the products available for sale on the marketplace.
- **Show recommended products** : The app provides personalized recommendations based on a user's preferences and past activity, helping them discover products they might be interested in.
- **Show bargains** : This feature displays products with discounted prices, special offers, or deals to attract users looking for cost-effective options
- **List of favorite products** :  Users can save and manage a list of their favorite products for quick access and future reference.
- **Filter products by name** : Users can search for specific products by entering keywords or filtering the products by name to quickly find what they are looking for.
- **Refresh posts** : This function allows users to manually refresh the product listings or posts to see the most up-to-date content.
- **Add to favorites** :  Users can add products they like to their list of favorites for easy access and tracking.
- **Set post as sold or unsold** : Sellers can mark their listed products as sold when they are no longer available, or as unsold when they are still available for purchase.
- **Delete an own post** : Sellers can remove their own product listings from the marketplace when they are no longer interested in selling the item.
- **List of own posts** : Sellers can view a list of the products they have posted for sale on the platform.
- **Remove a post from favorites** :  Users can remove products from their list of favorites if they are no longer interested in them.
- **Create a post** : Sellers can create new product listings with details such as title, description, price, and images.
- **Add photos from camera roll or take a new photo from camera** : When creating a post, users can upload images of the product from their device's camera roll or take new photos using the app's camera feature.
- **Send an alert to all users with my location** : Users notify all users about its location in any emergency case.
- **Log out** :  sers can log out of their accounts to protect their privacy and account security.
- **Recognize Internet's connection of an user** :The app can detect and display the user's current internet connection status, indicating whether they are connected to the internet or offline.
- **Save posts locally** :  Users can save posts or product listings locally on their device for offline access or viewing when they have limited or no internet connectivity.


### a. Android Features

- **Authentication** : This feature allows users to securely log in to the marketplace app using their credentials, such as a username and password.
- **Registration** :  Users can create a new account on the platform by providing their personal information.
- **List All products** : Users can browse and view a comprehensive list of all the products available for sale on the marketplace.
- **Show recommended products** : The app provides personalized recommendations based on a user's preferences and past activity, helping them discover products they might be interested in.
- **Show bargains** : This feature displays products with discounted prices, special offers, or deals to attract users looking for cost-effective options
- **List of favorite products** :  Users can save and manage a list of their favorite products for quick access and future reference.
- **Refresh posts** : This function allows users to manually refresh the product listings or posts to see the most up-to-date content.
- **Add to favorites** :  Users can add products they like to their list of favorites for easy access and tracking.
- **List of own posts** : Sellers can view a list of the products they have posted for sale on the platform.
- **Remove a post from favorites** :  Users can remove products from their list of favorites if they are no longer interested in them.
- **Create a post** : Sellers can create new product listings with details such as title, description, price, and images.
- **Add photos from camera roll or take a new photo from camera** : When creating a post, users can upload images of the product from their device's camera roll or take new photos using the app's camera feature.
- **Send an alert to all users with my location** : Users notify all users about its location in any emergency case.
- **Log out** :  Users can log out of their accounts to protect their privacy and account security.
- **Recognize Internet's connection of an user** :The app can detect and display the user's current internet connection status, indicating whether they are connected to the internet or offline.
- **Save posts locally** :  Users can save posts or product listings locally on their device for offline access or viewing when they have limited or no internet connectivity.
- **Like option to the posts** : Users are able to like a post. Once liked it is added to favorites, but the number of likes will display the most wanted items.

### b. Android BQs

#### Type 2 - Direct user experience improvement

1. According to the help alerts sent by users, which are the most unsafe places to buy or sell goods?

#### Type 3 - Features Analysis

1. What is the predominant time interval during which users tend to create and post product listings most frequently?

#### Type 5 or * 
 
1. What are the most and less favorite products of the users?

### b. iOS BQs

#### Type 4

1. Which courses or academic materials have the highest demand and can be targeted for affiliate marketing partnerships?

2. Over the past quarter, how often has the "Listing Feature" for academic materials been utilized compared to previous quarters?

#### Type 5 or * 

1. Considering our primary revenue is from transaction fees, are there certain times of the year (e.g., semester starts, exam periods) when transaction volumes peak?

### c. Android Eventual Connectivity strategies.
1. The login view will show an alert when clicking on the login button informing the user that he has no wifi or mobile data and will not be able to access the home view. This strategy avoids making calls to the backend when there is no internet.

![WhatsApp Image 2023-11-06 at 6 52 30 PM (1)](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69645925/d97eee9e-46e3-4a01-a062-9e47ca5d528d)

2. The sign up view will show an alert when clicking on the login button informing the user that he has no wifi or mobile data and will not be able to access the home view. This strategy avoids making calls to the backend when there is no internet.

![WhatsApp Image 2023-11-06 at 6 53 56 PM (1)](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69645925/80862e39-0619-438e-b19f-997d1bf5f0b4)

3.The user posts will show in the screen that there is no connection when detects the phone does not have internet  and will show the user post when there is connectiviy, and this strategy will avoid send requests to the backend when there is no internet.

![WhatsApp Image 2023-11-06 at 7 07 05 PM (3)](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69645925/2f8bdb1c-13f2-4450-873b-bb1946ff6b08)


4. The new posts screen will display a snackbar indicating that there is no connection and also showing that the user can fill the form to save the data locally as cache, and then when there is internet a post can be uploaded to the backend.

![WhatsApp Image 2023-11-06 at 7 07 04 PM (1)](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69645925/1060a962-3191-4314-9933-e2f8a8a9046c)


5. The home page will show in the screen that there is no connection when detects the phone does not have internet  and will show the user post when there is connectiviy, and this strategy will avoid send requests to the backend when there is no internet.

![WhatsApp Image 2023-11-06 at 7 07 06 PM](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69645925/281d4f01-a5d0-4c4a-b95f-d22aa110d951)

6. The Favorites page will show in the screen that there is no connection when detects the phone does not have internet  and will show the user post when there is connectiviy, and this strategy will avoid send requests to the backend when there is no internet.

![WhatsApp Image 2023-11-06 at 7 07 05 PM (2)](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69645925/b80ebbe4-692d-44ff-9c3a-eabc35a4699f)

7. The Bargains page will show in the screen that there is no connection when detects the phone does not have internet  and will show the user post when there is connectiviy, and this strategy will avoid send requests to the backend when there is no internet.

![WhatsApp Image 2023-11-06 at 7 07 05 PM](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69645925/bf06082a-0050-4e9e-9c0d-8ee873a9ab5f)

8. The Recommended page will show in the screen that there is no connection when detects the phone does not have internet  and will show the user post when there is connectiviy, and this strategy will avoid send requests to the backend when there is no internet.

![WhatsApp Image 2023-11-06 at 7 07 05 PM (1)](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69645925/3a956063-7575-4cb3-947f-20c6845cf6e6)

### c. iOS Eventual Connectivity strategies.
A class called NetworkManager was created that is used to check if the Internet connection is available
NetworkManager is a Singleton class, which means that there can only be one instance of this class in the entire application. It is achieved by declaring a static shared property and a private init() constructor to prevent multiple instances from being created.

The isInternetAvailable() method is a function that performs Internet connection verification. SCNetworkReachability is used here to determine if a connection is available.

Scenarios:

1. The homePage tells the user when there is internet connection, nevertheless, it keeps the data there so the user can use it offline.
https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69645925/c03db402-f0ca-4c8c-9cc4-7c041c411d94

2. The login won't be impossible to do without connection, once is tried it will show a non-generic message to the user. 
https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69645925/3a0aa411-d4d9-4c3e-8e2d-54eb562c388a

In the isInternetAvailable() method, a sockaddr_in structure is created that is used to represent a network address in the Internet Protocol version 4 (IPv4) format.
The function checks the flags that are obtained from SCNetworkReachabilityGetFlags. If the .reachable flag is present and the .connectionRequired flag is not present, an Internet connection is considered available.
### d. Android Local Storage Strategy
The images of the products taken with the camera, are saved locally in the phone with the use of Image Gallery Saver and the requesting of storage permissions.
### d. iOS Local Storage Strategy
Our local storage is mainly used for save personal data from the user once logged in, this work as a session storage as well, also allow us to save information dynamically and don’t be worry about the expire of the session only when a user logged out the information will be deleted it, also in this we handle some caching using this as a temporary or cached memory 
### e. Android multi-threading Strategy
The multithreading strategy is the use of the Future type with async and await usually in the Model files, specifically in the DAO, Repository and Controller folders.
### e. iOS multi-threading Strategy
In multithreading we have mainly two threads to execute actions the main thread which is the one running the app indeed fetches all in real time and excecute all the actions in real time, and we have other thread in background that one is responsible for create a lot of threads that executes actions like delete all favorites post, delete one favorite post, among others, those are threads that don’t affect the use of the app and allow us to don’t block by any chance the app, also we use the background for render images due some of them are large size and we don’t want to block the app to do that
### f. Android Caching Strategy
With the use of the dependency called Cache Manager, we save the form data locally in the cache  when there is no internet, and we save it in the device until the form data can uploaded to the backend, and after that the cache is removed.
### f. iOS Caching Strategy
We use local storage as a cache using time presets, something like a database or redis that we setup the time to fetch the data from the db in this case, we save the posts in our local storage and every 2 minutes that list get updated with the latest info from the db, also in certain moments when someone deletes a post the info updates even though isn’t the time for that, also we provide caching in our backend support, caching usually save records and update it if the last time checked was more than 30 secs ago we check again in our db
## g. Ethics Video

[Ethics Video](https://drive.google.com/file/d/1TRGaF8p01zgFU_w5puK9kKhErd46AhUQ/view?usp=sharing)
