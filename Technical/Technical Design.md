# Technical Design Overview

This page will cover the technical design of Exsta. The system as a whole is designed to be a microservices cluster, accessible through an API Management instance, which the user interacts with through the front-end. Which looks something like this:

[[/images/Technical/Exsta-SystemArchitecture.png]]
(Currently out of date, app services will each have their own SQL database)

The seperation of microservices between Azure Functions and Azure App Services was made based on the functionality of each service. Some services run continuously, whereas others are more logical when ran as a timed or triggered event. Each app service hosts its own database, being responsible for its own data. Communication between services happens through the Service Bus or an Event Grid, no direct API calls should be made between them. This makes usage of the outbox pattern possible.

