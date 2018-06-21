# What is dtrac?
Dtrac is a simple document time tracking application.
It is build for two reasons
1. To address a specific issue for a friend (will refer as customer)
2. To act as a learning material, to develop in Ruby on Rails
## Requirements
### Business Requirements
* Purpose is to track personnel documents, which are time bound. 
* Personnel has several types of documents. 
* Documents has start date and end date.
* Dates maybe given as start date and number of days to end date or as seperate dates
* Report to show over due / about to be overdue documents.
* Able to see reports on mobile phone.
* Entry should be as easy as possible
### Technical Requirements
* Customer doesn't want onsite server or such technical maintenance
* There is no other technical requirement so the application is written on developers wishes.
* Run on Ruby on Rails with PostgreSQL on Heroku as initial design
### Other
* Initial data will be loaded from an MS Excel Sheet by the developer
## Business Flow
### Business Objects
* Users
* Personnel
* Document
### Design
* Since this is an online application we have users to login to the system.
* Users are only authenticated and all have same access level. 
* No authorization.
* Each Personnel has a card with minimal information.
* Personnel names are unique and mandatory other fields are optional.
* Personnel may be active or not.
* Cannot enter or process inactive users
* Each Personnel has zero or more documents. 
* Document types are predefined and selected
* All fields are mandatory.
* Document status has three values: initial, processing, closed
* Currently there are two reports.
* Over Due reports show the personnel and the documents over dued as of the date report taken.
* Due reports show the personnel and the documents that will be over due in a month as of the date report taken.
# Project Status
Prepared a prototype application with the existing knowledge of the requirements and waiting for customer feedback.
