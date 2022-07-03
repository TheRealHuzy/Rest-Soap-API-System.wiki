## Rest Soap API System

Project description:

There are total of 6 distinct applications in this project. The first application runs on local server and can calculate the distance between two point on a globe taking into account its curvature. Application works like a state machine in which only specific commands are available in each state and only the application is in last state can it return the mentioned distance. First state is hibernation in which application can only be initialized. After it is initialized it can load the data and after that it can calculate distance. There are certain commands like 'status' that are always available. Depending on the request and status of the application in case of a forbidden or unknown command it will return appropriate error message.

The second application accesses rest response from third party API in cycles and saves it to the database. In case of an error in third party API response it is handled and saved in database as well. After each cycle the time period for requesting information is increased and if that timestamp includes desired current time offset the thread will sleep for a defined period of time. There two counter that count cycles for both expected and real number of cycles. In case of requesting data too close to current time the expected counter will increase as if there was no interruption at all but the real counter will still have the information that is representative of the cycles that actually happened.

<p align="center">
  <img src="https://raw.githubusercontent.com/TheRealHuzy/Simple-Soap-System/main/Simple%20Soap%20System.png" />
</p>

Third application is providing JAXRS endpoints for other applications to use. There are total of 4 endpoints and all API responses will return the data in JSON format. This application expects HTTP request methods GET, POST and DELETE. All of the data needed for creating responses to API request is in the database that is periodically updated by the second application. All requests go through authentication except for those that create a new user. Request for logging in creates a token that is saved in database and has its time limit after which it is no longer valid. All other requests require a valid token from a registered user to fulfill the API request. Appropriate error handling is implemented based on being registered, having a valid token, having requested information etc.
