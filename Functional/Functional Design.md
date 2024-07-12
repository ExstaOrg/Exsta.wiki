# Functional Design Document

This is the functional design document for Exsta, a portfolio project intended to display and improve skills related to .NET Azure workloads.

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

# Introduction

## Scope

This document outlines the functional specifications and requirements for the Exsta system. Exsta is a webshop-like solution which allows users to browse for and purchase products, much like a real webshop. It is intended to showcase skills within the .NET Azure workload and familiarity with systems and patterns commonly seen in this field, such as: Microservices, event based architecture, Azure function apps, servicebus integration and more.

## Purpose

This document serves as a guide for interested parties to learn more about the design behind Exsta and understand its different systems and functionalities.

# System overview

## System actors

* **Customer** (or simply **'User'**): Users who browse and purchase products, sometimes leaving reviews.
* **Admin**: Users who manage products, orders and customers.
* **System**: Automated processes within the webshop.
* **Warehouse staff**: Users who handle shipping and inventory (Note: Simplified).

# Entity Relation Diagram (ERD)

## ERD Description

The ERD depicts the data model of Exsta, including entities like Customer, Order, Product, Cart, and Shipment, and their relationships.

[[/images/Exsta-EntityRelationDiagram.png]]

The OrderProduct and CartProduct tables are used to track the relationships between those two tables without injecting lists of entities directly inside another entity as that can cause problems. This also allows for easy tracking of data relevant specifically to a product within a cart or order, such as the quantity of that product.

## ERD Enumerations

The enumerations found in the ERD above contain the following values:

[[/images/Exsta-FunctionalEnums.png]]

# Use Case Diagram (UCD)

The Use Case Diagram illustrates the interactions between the system actors and the system.

[[/images/Exsta-UseCaseDiagram.png]]