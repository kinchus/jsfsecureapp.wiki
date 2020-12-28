# JSF Secured Application

## Introduction
This project demonstrates how to integrate Apache Shiro and AWS Cognito among other frameworks to provide secure access to application resources. The overall design is that of a classical multitiered application involving technologies like MongoDB for data persistence, JSF 2.0 (via Apache MyFaces and Primefaces) for visualization, and Weld for CDI and glueing things together. 

## Secure Access to Application Resources
That's exactly what this project is all about so it's also what the application requirements are focused on:
### 1. Fine grained access control to application resources.
The application must be capable of limiting the access to certain resources or actions not just to the allowed users or roles, but just to those having the explicit permissions for acessing them. This feature is fully covered by Apache Shiro.
### 2. Declarative and configurable permission configuration.
There are a bunch of reasons that makes a code implementation of a roles/permissions schema a bad practise. It's much better for a developer to let someone else take this responsability by enabling this schema to be edited and stored as data that can later be processed by the application. As we are using MongoDB as the application database, a JSON document is the obvious choice for defining the set of roles and permissions.
### 3. Reliable and secure authentication mechanism, with high grade encryption for sensible data like passwords.
### 4. Easily pluggable backend for users database.

## User Management Features
1. The UI must provide a login view capable of managing these cases: Successful login, Unauthorized login (Wrong password or inexistent user), and Password Change Required (for first-time login attempts).
2. The UI must provide a restricted view (for ADMINISTRATOR roles) to perform basic CRUD operations on system users.
3. "Remember Me" feature, allowing a previously logged user to be automatically loged in on subsecuents visits.

