We default open source for all of our work. As such, we are happy to outline our engineering plan, our technology stack of open source tools and technologies, and our data ingestion techniques. 

# Schematic 
(insert image) 
(insert image) 
## Application architecture
The application using the React framework to build an easily maintainable and a interactive single page application. We decided to use Google’s Firebase PaaS to get simple hosting, authentication and authentication out of the box. After the static files of the application are build in a Docker container by our CI system, they are deployed to Firebase hosting to be accessible by the client. The client furthermore uses Mapbox for an interactive map and the Google places API for lockup of geographic coordinates. Firebase has the advantage of automated realtime syncing of data, which allows us to show new users and hazards in the admin view as soon as they get added to the database. 
The second part of the application is a node.js application running in a Docker container in Amazons’s Elastic Container Service. Also here the real-time nature of Firebase is of advantage which allowed us to easily implement a message queue for SMS notifications. As soon as the client creates a new entry in the notifications collection on Firebase, the backend get’s notified of this new entry and uses the information in it to send an notification through the Twilio API.


# Technology Stack


# How to Run and Install On Another Machine 