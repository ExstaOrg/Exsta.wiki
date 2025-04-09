# Technical Design Overview

This page will cover the technical design of Exsta. The system as a whole is designed to be a microservices cluster, accessible through an API Management instance, which the user interacts with through the front-end. 

## General Overview

The general system architecture is one of an isolated cluster of services with an APIM instance to access it, primarily accessed through the front-end website. Which looks something like this:

[[/images/Technical/Exsta-SystemArchitecture.png]]
*(Currently out of date, app services will each have their own SQL database)*

The seperation of microservices between Azure Functions and Azure App Services was made based on the functionality of each service. Some services run continuously, whereas others are ran as needed through a timed or triggered event. Each app service hosts its own database, being responsible for its own data. Communication between services happens through the Service Bus or an Event Grid, no direct API calls should be made between them. This makes usage of the outbox pattern possible.

## Services

Each microservice in Exsta has a single responsibility and its own datastore. Here's a simple overview of these services:

- **UserService**: Handles authentication, authorization, and user management.
- **ReportingService**: Aggregates data for reporting and insights.
// ToDo: Other services

Each service is isolated and communicates only via events or messages through the Service Bus/Event Grid.

## Communication

Communication is a central aspect in all IT systems, the way programs and systems interface with each other is core to system designing. Within microservices architecture it's even more important, whereas monolithic systems can get away with superfluous calls to sub-systems, every call between services within a microservices architecture is a request, adding precious milliseconds to the total time it takes to complete an application call. Requests can fail for many reasons, many more than a system call to another binary could, they are asynchronous in nature and all this overhead needs to be kept in mind when designing application layer functionality. 

Hence this chapter is dedicated to detailing the ways in which communications are handled within Exsta.

### Outbox Pattern

A core feature of microservices is loose coupling, one service's downtime should not affect another service. Hence when sending a request, if the destination service is down, that should be an expected issue and be handled as such. This is where the outbox pattern comes in handy. 

// ToDo: More on outbox pattern

## Environments

There are three environments implemented for Exsta, these are:
- **Local**: This is the environment of choice when running the application locally from Visual Studio. Intended to be used throughout the development, testing and maintenance stages. The secrets are retrieved from a secrets file associated with the given service and logs are written directly to the command line.
- **Dev**: This is the first deployed environment on Azure. It's intended to be used for late development purposes (pull requests with implementations needing deployed testing) and acceptance testing. The secrets are retrieved from a **dev** level keyvault and logging is found within associated Application Insights instances.
- **Prod**: This is the final deployed stage, intended to represent the *main* branch containing mostly fully completed features. Its secrets and logging is handled similarly as the **dev** environment, except at the **prod** level.

## Deployments



## Monitoring and Maintenance



## Security

A crucial aspect to designing a robust system is to ensure security is kept front and center as the design iterates. This chapter will cover the design of the security systems in place within Exsta. 

**An important note for the purposes of the design**, is that private endpoints and vnets were not an option (at the time of writing) due to budgetary constraints. Had they been available, the cluster would have been made solely accessible by the APIM instance in addition to the API key. 

### Layers of Security

There are two main layers of security. Firstly, the API can only be executed through APIM without, since it provides the API key. Secondly, the API uses JWT authentication and authorization to ensure users can only act within their auth limits. This ensures the API itself is difficult to use through unintended parties, so long as secrets are kept secret and rotated.

The APIM instance itself also has a subscription key implemented, however as the front end calls this instance for its queries, it can be captured rather trivially using dev tools from any browser. Hence this "security" layer is not worth taking seriously.

## Testing

For the purposes of testing the API's, Bruno was used, though any application within the Postman/Insomnia/etc. family would suffice. 
