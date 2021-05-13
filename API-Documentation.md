# API Documentation
### Table of Content:
- [Controllers](#Controllers)
  - [AccountController.cs](#AccountController.cs)
  - [BusinessPersonalController.cs](#BusinessPersonalController.cs)
  - [CampaignController.cs](#CampaignController.cs)
  - [CompanyController.cs](#CompanyController.cs)
  - [ContactController.cs](#ContactController.cs)
  - [DBConnection.cs](#DBConnection.cs)
  - [GroupController.cs](#GroupController.cs)
- [Email](#Email)
  - [EmailService.cs](#EmailService.cs)
- [Exception](#Exception)
  - [Except.cs](#Except.cs)
- [Models](#Models)
  - [Account.cs](#Account.cs)
  - [BusinessPersonal.cs](#BusinessPersonal.cs)
  - [Campaign.cs](#Campaign.cs)
  - [Company.cs](#Company.cs)
  - [Contact.cs](#Contact.cs)
  - [Group.cs](#Group.cs)
- [Schedulers](#Schedulers)
  - [BackgroundEmailer.cs](#BackgroundEmailer.cs)
- [Programs.cs](#Programs.cs)
- [Startup.cs](#Startup.cs)

## Controllers
This folder contains all the Controllers for every `GET`, `POST`, `PUT` and `DELETE`, and the connection to the Database


### AccountController.cs
This module contains the `GET` Http Requests for ApiController of Accounts

### `login(string email, string password)`
#### *Description*
This method calls the `user-exists` method from the Database. The database returns a value that is entered in a token.
#### *Parameters*
email - A String that contains the email from the textbox
password - A String that contains the password from the textbox
#### *Returns*
null if the token is -1, or the token itself

### `GetFields(int aid)`
#### *Description*
This method calls the `getAccDetails` method from the Database. Then, an Account type Object is made, calling the getAccountFactory().
#### *Parameters*
aid - An integer that contains the Account ID
#### *Returns*
accounts.getFields() object

### BusinessPersonalController.cs
This module contains the `POST` and `PUT` Http Requests of the ApiController for the Business and Personal type of Accounts

### CampaignController.cs
This module contains the `GET`, `POST`, `PUT` and `DELETE` Http Requests for ApiController of Accounts

### CompanyController.cs
This module contains the `POST` and `PUT` Http Requests of the ApiController for the Company type of Accounts

### ContactController.cs
This module contains the `GET`, `POST`, `PUT` and `DELETE` Http Requests for ApiController of Accounts

### DBConnection.cs
This module contains the `GET`, `POST`, `PUT` and `DELETE` Http Requests for ApiController of Accounts

### GroupController.cs
This module contains the `GET`, `POST`, `PUT` and `DELETE` Http Requests for ApiController of Accounts

## Email
## Exception
## Models
## Schedulers
## Programs.cs
## Startup.cs