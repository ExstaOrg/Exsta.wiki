# Technical Design Overview

This page will cover the technical design of Exsta. The system as a whole is designed to be a microservices cluster, accessible through an API Management instance, which the user interacts with through the front-end. Which looks something like this:

[[/images/Technical/Exsta-SystemArchitecture.png]]
*(Currently out of date, app services will each have their own SQL database)*

The seperation of microservices between Azure Functions and Azure App Services was made based on the functionality of each service. Some services run continuously, whereas others are ran as needed through a timed or triggered event. Each app service hosts its own database, being responsible for its own data. Communication between services happens through the Service Bus or an Event Grid, no direct API calls should be made between them. This makes usage of the outbox pattern possible.

## Communication

Communication is a central aspect in all IT systems, the way programs and systems interface with each other is core to system designing. Within microservices architecture it's even more important, whereas monolithic systems can get away with superfluous calls to sub-systems, every call between services within a microservices architecture is a request, adding precious milliseconds to the total time it takes to complete an application call. Requests can fail for many reasons, many more than a system call to another binary could, they are asynchronous in nature and all this overhead needs to be kept in mind when designing application layer functionality. 

Hence this chapter is dedicated to detailing the ways in which communications are handled within Exsta.

### Outbox Pattern

A core feature of microservices is loose coupling, one service's downtime should not affect another's. Hence when sending a request, if the destination service is down, that should be expected issue and be handled as such. This is where the outbox pattern comes in handy. 

// ToDo: More on outbox pattern

## Security

A crucial aspect to designing a robust system is to ensure security is kept front and center as the design iterates. This chapter will cover the design of the security systems in place within Exsta.

### Layers of Security

There are two main layers of security. Firstly, the API can only be executed through APIM without, since it provides the API key. Secondly, the API uses JWT authentication and authorization to ensure users can only act within their auth limits. This ensures the API itself is difficult to use through unintended parties, so long as secrets are kept secret and rotated.
