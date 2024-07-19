# Functional Design Document

This is the functional design document for Exsta, a portfolio project intended to display and improve skills related to .NET Azure workloads. This page is an abbreviated functional design to give a quick overview of all the functional specifications. 

# Table of Contents
- [Functional Design Document](#functional-design-document)
- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
  - [Scope](#scope)
  - [Purpose](#purpose)
- [System overview](#system-overview)
  - [System actors](#system-actors)
- [Entity Relation Diagram (ERD)](#entity-relation-diagram-erd)
  - [ERD Description](#erd-description)
  - [ERD Enumerations](#erd-enumerations)
- [Use Case Diagram (UCD)](#use-case-diagram-ucd)
  - [Key Use Cases](#key-use-cases)
    - [Customer](#customer)
    - [Admin](#admin)
    - [System](#system)
- [Business Processes](#business-processes)
  - [Send Order Confirmation](#send-order-confirmation)
  - [Monitor Shipments](#monitor-shipments)
  - [Manage Products/Customers/Reviews](#manage-productscustomersreviews)
  - [Monitor Orders](#monitor-orders)
- [Non-Functional Requirements](#non-functional-requirements)
  - [Performance](#performance)
  - [Security](#security)
  - [Usability](#usability)
  - [Scalability](#scalability)

# Introduction

## Scope

This page outlines the functional specifications and requirements for the Exsta system. Exsta is a webshop-like solution which allows users to browse for and purchase products, much like a real webshop. It is intended to showcase skills within the .NET Azure workload and familiarity with systems and patterns commonly seen in this field, such as: Microservices, event based architecture, Azure function apps, servicebus integration and more.

## Purpose

This page serves as a guide for interested parties to learn more about the design behind Exsta and understand its different systems and functionalities.

# System overview

## System actors

* **Customer** (or simply **'User'**): Users who browse and purchase products, sometimes leaving reviews.
* **Admin**: Users who manage products, orders and customers.
* **System**: Automated processes within the webshop.
* **Warehouse staff**: Users who handle shipping and inventory (Note: Simplified).

# Entity Relation Diagram (ERD)

## ERD Description

The ERD depicts the data model of Exsta, including entities like Customer, Order, Product, Cart, and Shipment, and their relationships.

[[/images/Functional/Exsta-EntityRelationDiagram.png]]

The OrderProduct and CartProduct tables are used to track the relationships between those two tables without injecting lists of entities directly inside another entity as that can cause problems. This also allows for easy tracking of data relevant specifically to a product within a cart or order, such as the quantity of that product.

## ERD Enumerations

The enumerations found in the ERD above contain the following values:

[[/images/Functional/Exsta-FunctionalEnums.png]]

# Use Case Diagram (UCD)

The Use Case Diagram illustrates the interactions between the system actors and the system.

[[/images/Functional/Exsta-UseCaseDiagram.png]]

## Key Use Cases

### Customer

- **Browse Products**: Customers can search for and view product details.
- **Manage Products in Cart**: Add, update, or remove products in their cart.
- **Purchase Products in Cart**: Complete the purchase of items in the cart.
- **Edit Customer Details**: Update personal information.
- **Review a Product**: Submit reviews for purchased products.

### Admin

- **Manage Products**: Add, update, or remove products.
- **Manage Orders**: Monitor and handle order-related issues.
- **Manage Customers**: View and edit customer details.
- **Generate Reports**: Create various reports for analysis.
- **Monitor Orders**: Track and update order statuses.

### System 

- **Send Order Confirmation**: Confirm order placement to the customer.
- **Send payment to third party**: Send payment requests to third party service.

# Business Processes

## Send Order Confirmation

This process involves confirming an order by sending it for approval and notifying the customer of the order status.

[[/images/Functional/Business-Processes/System/SendOrderConfirmation.png]]

## Monitor Shipments

This process involves sending shipment details to a third party, monitoring the status, and handling any issues that arise.

[[/images/Functional/Business-Processes/Warehouse-Staff/MonitorShipments.png]]

## Manage Products/Customers/Reviews

Admin users can add, update, or remove products from the catalog. This flow is the same for both customers and reviews and so it has been reduced to one process for managing entities.

[[/images/Functional/Business-Processes/Admin/ManageEntities.png]]

## Monitor Orders

Admin users can track order statuses and handle any issues.

[[/images/Functional/Business-Processes/Admin/MonitorOrders.png]]

# Non-Functional Requirements

## Performance

This is intended mostly as a demo project, and as such the performance requirements are that it should be able to handle a simple workload for an insignificant of concurrent users.

## Security

All customer data must be encrypted and access-controlled. Compliance with GDPR is not required since all data will be faked. Despite being faked it must still be treated as if it were truly sensitive data.

## Usability

The user interface should be intuitive and accessible to users with varying levels of technical expertise.

## Scalability

The system should be built to be able to scale horizontally to accommodate growing user bases and product catalogs.