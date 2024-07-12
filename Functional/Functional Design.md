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
- [Entity Relation Diagram](#entity-relation-diagram)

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

# Entity Relation Diagram

![Entity relation diagram of Exsta](../images/Exsta-EntityRelationDiagram.png)

