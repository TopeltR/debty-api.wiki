## Debty backend
Debtybackend endpoint listing
### About
| Url                                                                                                             | Version        | Contact                     | Terms of Service        | License                                                                             |
| --------------------------------------------------------------------------------------------------------------- | -------------- | --------------------------- | ----------------------- | ----------------------------------------------------------------------------------- |
| [ec2-3-93-154-97.compute-1.amazonaws.com:8080/](http://ec2-3-93-154-97.compute-1.amazonaws.com:8080/ "API url") | 0.0.1-SNAPSHOT | [](mailto: "Contact Email") | []( "Terms of Service") | [Apache License Version 2.0](https://www.apache.org/licenses/LICENSE-2.0 "License") |

### Schemes
| Scheme |
| ------ |

## Endpoints
## contacts/accept/{toId}/{fromId}
## POST
### acceptContactUsingPOST
acceptContact

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name   | In   | Description | Required? | Type    |
| ------ | ---- | ----------- | --------- | ------- |
| fromId | path | fromId      | true      | integer |
| toId   | path | toId        | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## contacts/add/{userId}/{contactId}
## POST
### addNewContactUsingPOST
addNewContact

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name      | In   | Description | Required? | Type    |
| --------- | ---- | ----------- | --------- | ------- |
| contactId | path | contactId   | true      | integer |
| userId    | path | userId      | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## contacts/all/{id}
## GET
### getAllAvailableContactsUsingGET
getAllAvailableContacts

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name | In   | Description | Required? | Type    |
| ---- | ---- | ----------- | --------- | ------- |
| id   | path | id          | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## contacts/incoming/{userId}
## GET
### getAllIncomingContactsUsingGET
getAllIncomingContacts

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name   | In   | Description | Required? | Type    |
| ------ | ---- | ----------- | --------- | ------- |
| userId | path | userId      | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## contacts/outgoing/{userId}
## GET
### getAllOutgoingContactsUsingGET
getAllOutgoingContacts

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name   | In   | Description | Required? | Type    |
| ------ | ---- | ----------- | --------- | ------- |
| userId | path | userId      | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## contacts/remove/{fromId}/{toId}
## DELETE
### declineRequestUsingDELETE
declineRequest

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 204      | No Content   |
| 401      | Unauthorized |
| 403      | Forbidden    |

### Parameters
| Name   | In   | Description | Required? | Type    |
| ------ | ---- | ----------- | --------- | ------- |
| fromId | path | fromId      | true      | integer |
| toId   | path | toId        | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## contacts/{userId}
## GET
### getAllUserContactsUsingGET
getAllUserContacts

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name   | In   | Description | Required? | Type    |
| ------ | ---- | ----------- | --------- | ------- |
| userId | path | userId      | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## contacts/{userId}/users
## GET
### getAllUserContactsAsPeopleUsingGET
getAllUserContactsAsPeople

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name   | In   | Description | Required? | Type    |
| ------ | ---- | ----------- | --------- | ------- |
| userId | path | userId      | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## debts
## POST
### saveDebtUsingPOST
saveDebt

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name | In   | Description | Required? | Type                     |
| ---- | ---- | ----------- | --------- | ------------------------ |
| debt | body | debt        | true      | [Debt](#debt-definition) |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## debts/user/{userId}
## GET
### getAllDebtsByUserIdUsingGET
getAllDebtsByUserId

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name   | In   | Description | Required? | Type    |
| ------ | ---- | ----------- | --------- | ------- |
| userId | path | userId      | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## debts/user/{userId}/total
## GET
### getTotalDebtBalanceUsingGET
getTotalDebtBalance

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name   | In   | Description | Required? | Type    |
| ------ | ---- | ----------- | --------- | ------- |
| userId | path | userId      | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## debts/{id}
## GET
### getDebtByIdUsingGET
getDebtById

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name | In   | Description | Required? | Type    |
| ---- | ---- | ----------- | --------- | ------- |
| id   | path | id          | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## DELETE
### deleteDebtUsingDELETE
deleteDebt

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 204      | No Content   |
| 401      | Unauthorized |
| 403      | Forbidden    |

### Parameters
| Name | In   | Description | Required? | Type    |
| ---- | ---- | ----------- | --------- | ------- |
| id   | path | id          | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## debts/{id}/accept/{isAccept}
## PUT
### acceptDeclineDebtUsingPUT
acceptDeclineDebt

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name     | In   | Description | Required? | Type    |
| -------- | ---- | ----------- | --------- | ------- |
| id       | path | id          | true      | integer |
| isAccept | path | isAccept    | true      | boolean |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## debts/{id}/confirm
## PUT
### confirmDebtUsingPUT
confirmDebt

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name | In   | Description | Required? | Type    |
| ---- | ---- | ----------- | --------- | ------- |
| id   | path | id          | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## debts/{id}/pay
## PUT
### payDebtUsingPUT
payDebt

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name | In   | Description | Required? | Type    |
| ---- | ---- | ----------- | --------- | ------- |
| id   | path | id          | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## events
## POST
### addEventUsingPOST
addEvent

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name  | In   | Description | Required? | Type                       |
| ----- | ---- | ----------- | --------- | -------------------------- |
| event | body | event       | true      | [Event](#event-definition) |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## events/user/{userId}
## GET
### getAllEventsByUserIdUsingGET
getAllEventsByUserId

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name   | In   | Description | Required? | Type    |
| ------ | ---- | ----------- | --------- | ------- |
| userId | path | userId      | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## events/{eventId}/close
## POST
### closeEventUsingPOST
closeEvent

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name    | In    | Description | Required? | Type    |
| ------- | ----- | ----------- | --------- | ------- |
| eventId | path  | eventId     | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## events/{eventId}/debts
## GET
### getDistributedDebtCalculationUsingGET
getDistributedDebtCalculation

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name    | In   | Description | Required? | Type    |
| ------- | ---- | ----------- | --------- | ------- |
| eventId | path | eventId     | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## events/{id}
## GET
### getEventByIdUsingGET
getEventById

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name | In   | Description | Required? | Type    |
| ---- | ---- | ----------- | --------- | ------- |
| id   | path | id          | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## DELETE
### deleteEventByIdUsingDELETE
deleteEventById

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 204      | No Content   |
| 401      | Unauthorized |
| 403      | Forbidden    |

### Parameters
| Name | In   | Description | Required? | Type    |
| ---- | ---- | ----------- | --------- | ------- |
| id   | path | id          | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## events/{id}/bills
## POST
### saveBillUsingPOST
saveBill

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name | In   | Description | Required? | Type                     |
| ---- | ---- | ----------- | --------- | ------------------------ |
| bill | body | bill        | true      | [Bill](#bill-definition) |
| id   | path | id          | true      | integer                  |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## events/{id}/bills/{billId}
## DELETE
### deleteBillUsingDELETE
deleteBill

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 204      | No Content   |
| 401      | Unauthorized |
| 403      | Forbidden    |

### Parameters
| Name   | In   | Description | Required? | Type    |
| ------ | ---- | ----------- | --------- | ------- |
| billId | path | billId      | true      | integer |
| id     | path | id          | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## users
## PUT
### updateUserUsingPUT
updateUser

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name | In   | Description | Required? | Type                               |
| ---- | ---- | ----------- | --------- | ---------------------------------- |
| user | body | user        | true      | [PersonDto](#persondto-definition) |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## users/email/{email}
## GET
### getUserByEmailUsingGET
getUserByEmail

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name  | In   | Description | Required? | Type   |
| ----- | ---- | ----------- | --------- | ------ |
| email | path | email       | true      | string |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## users/id/{id}
## GET
### getUserByIdUsingGET
getUserById

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name | In   | Description | Required? | Type    |
| ---- | ---- | ----------- | --------- | ------- |
| id   | path | id          | true      | integer |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## users/loggedIn
## GET
### getLoggedInUserUsingGET
getLoggedInUser

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
| 200      | OK           |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name | In    | Description | Required? | Type   |
| ---- | ----- | ----------- | --------- | ------ |
| name | query |             | false     | string |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes |
| -------- |
| None     |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## users/register
## POST
### registerUsingPOST
register

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name     | In   | Description | Required? | Type                               |
| -------- | ---- | ----------- | --------- | ---------------------------------- |
| userForm | body | userForm    | true      | [PersonDto](#persondto-definition) |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## users/signout
## POST
### logoutDoUsingPOST
logoutDo

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name | In | Description | Required? | Type |
| ---- | -- | ----------- | --------- | ---- |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## users/{id}/bankAccount
## POST
### addBankAccountForUserUsingPOST
addBankAccountForUser

### Expected Response Types
| Response | Reason       |
| -------- | ------------ |
|          |              |
| 200      | OK           |
| 201      | Created      |
| 401      | Unauthorized |
| 403      | Forbidden    |
| 404      | Not Found    |

### Parameters
| Name        | In   | Description | Required? | Type                                   |
| ----------- | ---- | ----------- | --------- | -------------------------------------- |
| bankAccount | body | bankAccount | true      | [BankAccount](#bankaccount-definition) |
| id          | path | id          | true      | integer                                |

### Content Types Produced
| Produces |
| -------- |
| */*      |

### Content Types Consumed
| Consumes         |
| ---------------- |
| application/json |

### Security
| Id   | Scopes |
| ---- | ------ |
| None | None   |
## Security Definitions
| Id | Type | Flow | Authorization Url | Name | In | Scopes |
| -- | ---- | ---- | ----------------- | ---- | -- | ------ |

| Scope | Description |
| ----- | ----------- |
## Definitions
### BankAccount Definition
| Property  | Type   | Format    |
| --------- | ------ | --------- |
| createdAt | string | date-time |
| modified  | string | date-time |
| name      | string |           |
| number    | string |           |
### Bill Definition
| Property     | Type                         | Format    |
| ------------ | ---------------------------- | --------- |
|              |                              |           |
| description  | string                       |           |
| creator      | [Person](#person-definition) |           |
| createdAt    | string                       | date-time |
| billPayments | array                        |           |
| title        | string                       |           |
| currency     | string                       |           |
| id           | integer                      | int64     |
| modifiedAt   | string                       | date-time |
| buyer        | [Person](#person-definition) |           |
| people       | array                        |           |
| sum          | number                       |           |
### BillPayment Definition
| Property   | Type                                        | Format    |
| ---------- | ------------------------------------------- | --------- |
|            | string                                      |           |
| createdAt  | integer                                     | date-time |
| id         | string                                      | int64     |
| modifiedAt | :link                                       | date-time |
| person     | {:text "Person", :url "#person-definition"} |           |
| sum        | number                                      |           |
### Contact Definition
| Property   | Type                         | Format    |
| ---------- | ---------------------------- | --------- |
| accepted   | boolean                      |           |
| createdAt  | string                       | date-time |
| from       | [Person](#person-definition) |           |
| id         | integer                      | int64     |
| modifiedAt | string                       | date-time |
| to         | [Person](#person-definition) |           |
### Debt Definition
| Property   | Type                                        | Format    |
| ---------- | ------------------------------------------- | --------- |
|            | string                                      |           |
| closedAt   | string                                      | date-time |
| createdAt  | [Person](#person-definition)                | date-time |
| payer      | string                                      |           |
| title      | string                                      |           |
| currency   | string                                      |           |
| status     | integer                                     |           |
| id         | string                                      | int64     |
| modifiedAt | :link                                       | date-time |
| receiver   | {:text "Person", :url "#person-definition"} |           |
| owner      | :link                                       |           |
| sum        | {:text "Person", :url "#person-definition"} |           |
### Event Definition
| Property    | Type                                        | Format    |
| ----------- | ------------------------------------------- | --------- |
|             | string                                      |           |
| description | string                                      |           |
| closedAt    | string                                      | date-time |
| createdAt   | string                                      | date-time |
| title       | integer                                     |           |
| id          | string                                      | int64     |
| modifiedAt  | array                                       | date-time |
| people      | :link                                       |           |
| owner       | {:text "Person", :url "#person-definition"} |           |
| bills       | array                                       |           |
### Person Definition
| Property    | Type                                                  | Format    |
| ----------- | ----------------------------------------------------- | --------- |
| bankAccount |                                                       |           |
| created     | :link                                                 | date-time |
| email       | {:text "BankAccount", :url "#bankaccount-definition"} |           |
| firstName   | string                                                |           |
| id          | string                                                | int64     |
| lastName    | string                                                |           |
| modifiedAt  | integer                                               | date-time |
| password    | string                                                |           |
### PersonDto Definition
| Property             | Type                                   | Format |
| -------------------- | -------------------------------------- | ------ |
|                      | [BankAccount](#bankaccount-definition) |        |
| bankAccount          | string                                 |        |
| email                | string                                 |        |
| firstName            | integer                                |        |
| id                   | string                                 | int64  |
| lastName             | string                                 |        |
| password             | string                                 |        |
### ResponseEntity Definition
| Property        | Type    | Format |
| --------------- | ------- | ------ |
|                 |         |        |
| body            | object  |        |
| statusCode      | string  |        |
| statusCodeValue | integer | int32  |
## Additional Resources
[]( "External Documentation")