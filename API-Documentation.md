# API Documentation
### Table of Content:
- [Controllers](#Controllers)
  - [AccountsController.cs](#AccountsControllercs)
  - [BusinessPersonalsController.cs](#BusinessPersonalsControllercs)
  - [CampaignsController.cs](#CampaignsControllercs)
  - [CompanysController.cs](#CompanysControllercs)
  - [ContactsController.cs](#ContactsControllercs)
  - [DBConnection.cs](#DBConnectioncs)
  - [GroupsController.cs](#GroupsControllercs)
- [Email](#Email)
  - [EmailService.cs](#EmailServicecs)
- [Exception](#Exception)
  - [Except.cs](#Exceptcs)
- [Models](#Models)
  - [Account.cs](#Accountcs)
  - [BusinessPersonal.cs](#BusinessPersonalcs)
  - [Campaign.cs](#Campaigncs)
  - [Company.cs](#Companycs)
  - [Contact.cs](#Contactcs)
  - [Group.cs](#Groupcs)
- [Schedulers](#Schedulers)
  - [BackgroundEmailer.cs](#BackgroundEmailercs)
- [Programs.cs](#Programscs)
- [Startup.cs](#Startupcs)

## Controllers
This folder contains all the Controllers for every `GET`, `POST`, `PUT` and `DELETE`, and the connection to the Database

### AccountsController.cs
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

### `GetBasic(int aid)`
#### *Description*
This method calls the `getAccDetails` method from the Database. Then, an Account type Object is made, calling the getAccountFactory().
#### *Parameters*
aid - An integer that contains the Account ID
#### *Returns*
accounts.getBasicInfo() object

### `Get(int id)`
#### *Description*
This method calls the `getAccDetails` method from the Database. Then, an Account type Object is made, calling the getAccountFactory().
#### *Parameters*
aid - An integer that contains the Account ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok(account)

### `getAccountFactory(MySqlDataReader reader, int id)`
#### *Description*
This method, depending on the `type` that is given from the Database, creates a `Company` or a `BusinessPersonal` type of Account
#### *Parameters*
MySqlDataReader reader - Provides the connection to the database
int id - An integer that contains the Account ID
#### *Returns*
returnAcc object

### BusinessPersonalsController.cs
This module contains the `POST` and `PUT` Http Requests of the ApiController for the Business and Personal type of Accounts

### `Post(BusinessPersonal bp)`
#### *Description*
This method calls the `addBusiness_Personal` form the Database
#### *Parameters*
BusinessPersonal bp - An object that contains the parameters given from the Front-End
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### `Put(int aid, BusinessPersonal bp)`
#### *Description*
This method calls the `editBusiness_Personal` form the Database
#### *Parameters*
BusinessPersonal bp - An object that contains the parameters given from the Front-End
int aid - An integer that contains the Account ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### CampaignsController.cs
This module contains the `GET`, `POST`, `PUT` and `DELETE` Http Requests for ApiController of Accounts

### `GetNumOfPages(int aid, string query, int numOfRows, int gid)`
#### *Description*
This method calls the `numOfPagesInCamps` form the Database
#### *Parameters*
aid - An integer that contains the Account ID
query - 
numOfRows - An integer that contains the number of Rows
gid - An integer that contains the Group ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok(dec)

### `Get(int aid, int pageNum, string query, int numOfRows, int gid)`
#### *Description*
This method calls the `getCamps` form the Database, then calls the components of the Campaigns
#### *Parameters*
aid - An integer that contains the Account ID
pageNum - An integer that contains the number of Pages
query - 
numOfRows - An integer that contains the number of Rows
gid - An integer that contains the Group ID
#### *Returns*
ActionResult result which can either be a null, or Ok(campaigns)

### `getCampFromCaid(int caid)`
#### *Description*
This method calls the `getCamps` form the Database, then calls the components of a certain Campaign
#### *Parameters*
int caid - An integer that contains the CampaignID
#### *Returns*
camp Object which can either be a BadRequest, or contains a campaign

### `Post(Campaign camp, int aid, int gid)`
#### *Description*
This method calls the `addCampaign` form the Database
#### *Parameters*
Campaign camp - An object that contains the parameters given from the Front-End
aid - An integer that contains the Account ID
gid - An integer that contains the Group ID
#### *Returns*
ActionResult result which can either be a BadRequest, or Ok() with the id

### `sendCampaign(int caid)`
#### *Description*
This method creates a new EmailService type Object, then calls EmailerHelper.addEmail 
#### *Parameters*
int caid - An integer that contains the CampaignID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### `sendCampaignOnce(int caid)`
#### *Description*
This method creates a new EmailService type Object, then calls EmailerHelper.addEmail, so the email can be send once
#### *Parameters*
int caid - An integer that contains the CampaignID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### `Put(int aid, Campaign camp)`
#### *Description*
This method calls the `editCampaign` form the Database
#### *Parameters*
Campaign camp - An object that contains the parameters given from the Front-End
aid - An integer that contains the Account ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### `Delete(int id, Campaign camp)`
#### *Description*
This method calls the `deleteCamp` form the Database
#### *Parameters*
Campaign camp - An object that contains the parameters given from the Front-End
aid - An integer that contains the Account ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### `multipleDelete(List<int> C, int aid)`
#### *Description*
This method calls the `addBusiness_Personal` form the Database, then sends to it the created object
#### *Parameters*
List<int> C - A list of integers, that contains the IDs that will be deleted
aid - An integer that contains the Account ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### CompaniesController.cs
This module contains the `POST` and `PUT` Http Requests of the ApiController for the Company type of Accounts

### `Post(Company c)`
#### *Description*
This method calls the `addCompany` form the Database
#### *Parameters*
Company c - An object that contains the parameters given from the Front-End
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### `Put(int aid, Company c)`
#### *Description*
This method calls the `editCompany` form the Database
#### *Parameters*
Company c - An object that contains the parameters given from the Front-End
int aid - An integer that contains the Account ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### ContactsController.cs
This module contains the `GET`, `POST`, `PUT` and `DELETE` Http Requests for ApiController of Accounts

### `GetNumOfPages(int aid, string query, int numOfRows, int gid)`
#### *Description*
This method calls the `numOfPagesInConts` form the Database
#### *Parameters*
aid - An integer that contains the Account ID
query - 
numOfRows - An integer that contains the number of Rows
gid - An integer that contains the Group ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok(dec)

### `Get(int aid, int pageNum, string query, int numOfRows, int gid)`
#### *Description*
This method calls the getContactsform the Database
#### *Parameters*
aid - An integer that contains the Account ID
pageNum - An integer that contains the number of Pages
query - 
numOfRows - An integer that contains the number of Rows
gid - An integer that contains the Group ID
#### *Returns*
ActionResult result which can either be a null, or Ok(contacts)

### `Post(Contact cont, int aid, int gid)`
#### *Description*
This method calls the `addCampaign` form the Database
#### *Parameters*
Contact cont - An object that contains the parameters given from the Front-End
aid - An integer that contains the Account ID
#### *Returns*
ActionResult result which can either be a BadRequest, or Ok()

### `multiplePost(List<Contact> contacts, int aid, int gid)`
#### *Description*
This method calls the `addContact` multiple times fromthe Database
#### *Parameters*
List<Contact> contacts - A list of integers, that contains the IDs that will be added
aid - An integer that contains the Account ID
gid - An integer that contains the Group ID
#### *Returns*
ActionResult result which can either be a BadRequest, or Ok(), or Ok("These Contacts were not added: " + WrongCred)

### `Put(Contact cont, int id)`
#### *Description*
This method calls the `editContact` form the Database
#### *Parameters*
Contact cont - An object that contains the parameters given from the Front-End
id - An integer that contains the Account ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### `Delete(Contact cont, int id)`
#### *Description*
This method calls the `deleteContact` form the Database
#### *Parameters*
Contact cont - An object that contains the parameters given from the Front-End
id - An integer that contains the Account ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### `multipleDelete(List<int> C, int aid)`
#### *Description*
This method calls the `deleteContact` multiple times form the Database
#### *Parameters*
List<int> C - A list of integers, that contains the IDs that will be deleted
aid - An integer that contains the Account ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

## DBConnection.cs
This module is responsible for the connection to the database

### `DBConnection()`
#### *Description*
This method inserts into the myConnection the details that needs for the connection
#### *Parameters*
`Nothing`
#### *Returns*
`Nothing`

### `MySqlConnection connect()`
#### *Description*
This method is responsible for the connection of the Database
#### *Parameters*
`Nothing`
#### *Returns*
connection

### `disconnect()`
#### *Description*
This method is responsible for the disconnection of the Database
#### *Parameters*
`Nothing`
#### *Returns*
`Nothing`

### GroupsController.cs
This module contains the `GET`, `POST`, `PUT` and `DELETE` Http Requests for ApiController of Accounts

### `Get(int aid)`
#### *Description*
This method calls the `getAllGroups` form the Database
#### *Parameters*
aid - An integer that contains the Account ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok(group)

### `GetContacts(int aid, int gid)`
#### *Description*
This method calls the `getContactsInGroup` form the Database
#### *Parameters*
aid - An integer that contains the Account ID
gid - An integer that contains the Group ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok(contacts)

### `Post(int aid, string gname)`
#### *Description*
This method calls the `addGroup` form the Database
#### *Parameters*
aid - An integer that contains the Account ID
gname - A String that contains the name of the new group
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### `Put(Group gr, int aid)`
#### *Description*
This method calls the `editGroup` form the Database
#### *Parameters*
aid - An integer that contains the Account ID
gr - An Object that contains the name and the id of the Group
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

### `Delete(int gid, int aid)`
#### *Description*
This method calls the `deleteGroup` form the Database
#### *Parameters*
aid - An integer that contains the Account ID
gid - An integer that contains the Group ID
#### *Returns*
ActionResult result which can either be a BadRequest, either Ok()

## Email
This folder contains `EmailService` and `mailSender` classes. These class is responsible for the variables that will be used for the emails. Here, the mail, userClient, and to which contacts the emails will be sent, are initialized

## Exception
This folder contains the exceptions for the base program
### Except.cs
The Custom Exceptions that were used from the `Except.cs`
* `GeneralException`
* `MultiplePostException`
* `CampaignIsNullException`

## Models
This folder contains all the Models that are used from the program
### Account.cs
It contains the getters and setters for every aspect of the Accounts and the Object `getBasicInfo()`

### BusinessPersonal.cs
It contains the getters and setters for every aspect of the Business Personal type of Accounts and the Object `getFields()`

### Campaign.cs
It contains the getters and setters for every aspect of the Campaign and the method `ToString()`

### Company.cs
It contains the getters and setters for every aspect of the Company type of Accounts and the Object `getFields()`

### Contact.cs
It contains the getters and setters for every aspect of the Contact and the method `ToString()`

### Group.cs
It contains the getters and setters for every aspect of the Group

## Schedulers
This Folder contains the class `BackgroundEmailer`. This class is responsible for scheduling the times that the emails will be sent in the chosen contacts

## Programs.cs
In this folder, class `EmailService` exists.

### `EmailService`
This is where the Main() exists in our program.

## Startup.cs
This class is used for the starting of the process. From this class, the emails are being send to the emails that are given.