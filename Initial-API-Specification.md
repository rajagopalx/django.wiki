Note:

This is temporary and I know this is poor specification. In one or two days We will move into [swagger](http://editor.swagger.io/), [DRF-Swagger](https://github.com/marcgibbons/django-rest-swagger) for our API Specifications and Documentation Purpose.

## AnyOne

`/api/register`

POST  Register as new user


## Admin Only

**Courier**

`/api/courier`

GET       List all couriers <br/>
POST      Create new courier <br/>
PUT       Update courier details

**Seller**

`/api/seller`

GET       List all sellers <br/>
DELETE    Delete a seller

**Seller's Orders**

`/api/seller/<seller-id>/orders`

GET      Get Orders of particular seller


**Docket Number**

`/api/docker_no `      

GET  List all Docket Numbers <br/>
POST  Create single or multiple docket numbers <br/>
PUT  Update Docket Numbers <br/>
DELETE  Delete a docker number <br/>


## Sellers

**`All APIs are associate with logged in seller. For Ex, If we list orders, orders belong to logged in seller must shown`**

**Authentication**

`/api/login`

POST  Return JWT Token if login successful

`/api/logout`

POST Logout Current User

**Orders**

`/api/seller/order`

GET  List all orders of requested seller including packages <br/>
POST Create single or bulk orders

`/api/seller/order/<order-id>`

GET  Get Details of Particular Order <br/>
PUT  Update Order Details <br/>
DELETE Delete Order only if pickup request not sent

**Communication**

`/api/seller/email`

GET  list all emails <br/>
POST  Add an email <br/>
PUT  Update email details<br/>
DELETE  Delete emails <br/>

`/api/seller/mobile_no`  (Least Pr)

GET  list all mobile numbers <br/>
POST  Add an mobile no with OTP <br/>
PUT  Update mobile no details<br/>
DELETE  Delete mobile no <br/>

**Notification to Seller's Customer from Seller Email Settings**

`/api/seller/email_setting`

GET  list detail of email setting <br/>
POST Create new email setting <br/>
PUT  Update email setting <br/>
DELETE Delete Email setting <br/>