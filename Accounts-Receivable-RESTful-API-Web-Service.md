## Accounts Receivable Web Service


## Payment Entry
### Managing Screens, Batches, ARDoc, and ARTran
#### Create a payment entry
Payment Entry requires several steps to create a payment entry:

1. create the screen object
2. update the batch and ARDoc objects for overrides you want to make
3. create ARTran records
4. Save the screen back to the web service

**You can download an example c# project for Payment Entry [here](https://github.com/CatalinaTechnology/ctDynamicsSL/tree/master/REST/Examples/accountsReceivableRESTClient)**

#### Retrieve an existing payment entry screen
* **Description**: Retrieves an existing payment entry screen based on the batNbr passed
* **Endpoint**: /api/accountsReceivable/paymentEntry/screen/{batNbr}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``PaymentEntryScreen`` object returned that matches the batNbr passed
* **Online Help**: [Help]()

#### Get new payment entry screen from a template
* **Description**: Creates a new payment entry screen and fills in defaults.  You can pass a template screen object for initial values.
* **Endpoint**: /api/accountsReceivable/paymentEntry/templates/getNewScreen
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``PaymentEntryScreen``
* **Response PayLoad**: ``PaymentEntryScreen`` object returned with defaults created
* **Online Help**: [Help]()

#### Get new ARTran from a template
* **Description**: Will create an ARTran object, filling in defaults of fields not passed in the template.
* **Endpoint**: /api/accountsReceivable/paymentEntry/templates/getNewARTran
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``ARTran``
* **Response PayLoad**: ``ARTran`` object returned with defaults created
* **Online Help**: [Help]()


#### Save a new payment entry screen
* **Description**: This will create a new payment entry screen in SL based on the screen passed.  Defaults will be set on fields not sent. 
* **Endpoint**: /api/accountsReceivable/paymentEntry/screen
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``PaymentEntryScreen``
* **Response PayLoad**: ``PaymentEntryScreen`` object returned with defaults created
* **Online Help**: [Help]()


#### Update an existing payment entry Screen
* **Description**: This will update an existing payment entry screen based on the object passed 
* **Endpoint**: /api/accountsReceivable/paymentEntry/screen
* **HTTP Method**: ``PUT``
* **Request PayLoad**: ``PaymentEntryScreen``
* **Response PayLoad**: ``PaymentEntryScreen`` object returned with defaults created
* **Online Help**: [Help]()

### PV Lookups
ctDynamicsSL web services also allow you to do your typical PV Lookups for certain DynamicsSL fields.
#### Retrieve projects
* **Description**: Retrieve all projects matching the partial projectID search.  The projectID is automatically wildcarded on both the left and right of the string you pass.
* **Endpoint**: /api/accountsReceivable/paymentEntry/pvLookup/projects?projectID={projectID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: Collection of [PJPROJ]() objects.
* **Online Help**: [Help]()


# HTTP Request PayLoads

## PaymentEntryScreen 
This is used to retrieve and set the payment entry screen in Dynamics SL AR.

| Attribute                  | Description    | 
| -------------------------- | :------------- | 
| Batch                     | Batch(myBatch) | 

## Batch
Description for Batch

| Attribute                  | Description    | 
| -------------------------- | :------------- | 
| BatNbr                     | This is the batch number for the batch | 