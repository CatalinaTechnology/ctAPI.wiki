## Customers Web Service

### Payload objects

The below objects define various payloads used by the customers web service.

* [Address](https://github.com/CatalinaTechnology/ctAPI/wiki/Address-Payload)
* [Customer](https://github.com/CatalinaTechnology/ctAPI/wiki/Customer-Payload)
* [CustomerEDI](https://github.com/CatalinaTechnology/ctAPI/wiki/CustomerEDI-Payload)
* [CustContact](https://github.com/CatalinaTechnology/ctAPI/wiki/CustContact-Payload)
* [CustomerQueueItem](https://github.com/CatalinaTechnology/ctAPI/wiki/CustomerQueueItem-Payload)
* [Currncy](https://github.com/CatalinaTechnology/ctAPI/wiki/Currncy-Payload)
* [CustClass](https://github.com/CatalinaTechnology/ctAPI/wiki/CustClass-Payload)
* [PriceClass](https://github.com/CatalinaTechnology/ctAPI/wiki/PriceClass-payload)
* [SubAcct](https://github.com/CatalinaTechnology/ctAPI/wiki/SubAcct-Payload)
* [Terms](https://github.com/CatalinaTechnology/ctAPI/wiki/Terms-Payload)


### Customer based functions

#### Retrieve an existing customer
* **Description**: Will receive an existing customer based on the custID passed
* **Endpoint**: /api/customer/{custID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``Customer`` object returned that matches the custID passed
* **Online Help**: [Help]()
* **Action Result**: 200 for success, 404 for not found

#### Retrieve an Customer Queue
* **Description**: Will retrieve all customers that have changed since the last retrieve
* **Endpoint**: /api/customer/queue
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``CustomerQueueItem[]``
* **Online Help**: [Help]()
* **Action Result**: 200 for success, anything else is an error

#### Save a new customer
* **Description**: Saves a new customer
* **Endpoint**: /api/customer
* **HTTP Method**: ``POST``
* **Request PayLoad**:  ``Customer`` object of the customer to save.
* **Response PayLoad**: ``Customer`` object returned of the saved customer after SL applies changes, defaults, etc.
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error


#### Update an existing customer
* **Description**: Saves a new customer
* **Endpoint**: /api/customer
* **HTTP Method**: ``PUT``
* **Request PayLoad**:  ``Customer`` object of the customer to save.
* **Response PayLoad**: ``Customer`` object returned of the saved customer after SL applies changes, defaults, etc.
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error


#### Get shipto addresses for a customer
* **Description**: Retrieves all shipto addresses for a customer
* **Endpoint**: /api/customer/{custID}/shipToAddresses
* **HTTP Method**: ``GET``
* **Request PayLoad**:  No Payload
* **Response PayLoad**: ``Address`` array of addresses matching the custID
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error



#### Get a particular shipto addresses for a customer based on the shipToID
* **Description**: Retrieves all shipto addresses for a customer
* **Endpoint**: /api/customer/{custID}/shipToAddresses/{shipToID}
* **HTTP Method**: ``GET``
* **Request PayLoad**:  No Payload
* **Response PayLoad**: ``Address`` array of addresses matching the custID and shipToID
* **Online Help**: [Help]()
* **Action Result**: 200 for success, 404 for address not found



#### Save an address for a customer
* **Description**: Save a new address for a customer
* **Endpoint**: /api/customer/{custID}/shipToAddresses
* **HTTP Method**: ``POST``
* **Request PayLoad**:  ``Address`` object for the new address to be saved
* **Response PayLoad**: No Payload
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error



#### Update an address for a customer
* **Description**: Update an existing address for a customer
* **Endpoint**: /api/customer/{custID}/shipToAddresses
* **HTTP Method**: ``PUT``
* **Request PayLoad**:  ``Address`` object for the new address to be saved
* **Response PayLoad**: No Payload
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error



#### Get all customer contact for a customer
* **Description**: Retrieves all shipto addresses for a customer
* **Endpoint**: /api/customer/{custID}/customerContacts
* **HTTP Method**: ``GET``
* **Request PayLoad**:  No Payload
* **Response PayLoad**: ``CustContact`` array of CustContacts matching the custID
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error



#### Get a particular customer contact for a customer based on the contactID
* **Description**: Retrieves all shipto addresses for a customer
* **Endpoint**: /api/customer/{custID}/customerContacts/{contactID}
* **HTTP Method**: ``GET``
* **Request PayLoad**:  No Payload
* **Response PayLoad**: ``CustContact`` array of CustContacts matching the custID
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error


### PV Lookups
PV Lookups are a way to retrieve lists of values used to fill in various fields. Each field in the PV lookup is right wildcarded. Meaning you can put a partial word in and the system will use the left most characters for a partial word search.

#### Retrieve all currencies in the system
* **Description**: Retrieves all currencies in the SL system
* **Endpoint**: /api/customer/pvLookup/currencies
* **HTTP Method**: ``GET``
* **Request PayLoad**:  No Payload
* **Response PayLoad**: ``Currncy`` array of currencies in the system
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error



#### Retrieve all taxID's in the system
* **Description**: Retrieves all taxID's in the SL system
* **Endpoint**: /api/customer/pvLookup/taxIDs
* **HTTP Method**: ``GET``
* **Request PayLoad**:  No Payload
* **Response PayLoad**: ``String`` this returns a simple string array of the taxID's in the system
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error


#### Retrieve customer classes
* **Description**: Retrieves all customer classes in the SL system
* **Endpoint**: /api/customer/pvLookup/customerClasses
* **HTTP Method**: ``GET``
* **Request PayLoad**:  No Payload
* **Response PayLoad**: ``CustClass`` this returns an array of CustClass objects
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error



#### Retrieve price classes
* **Description**: Retrieves all price classes in the system
* **Endpoint**: /api/customer/pvLookup/priceClasses
* **HTTP Method**: ``GET``
* **Request PayLoad**:  No Payload
* **Response PayLoad**: ``PriceClass`` this returns an array of PriceClass objects
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error



#### Retrieve subaccounts
* **Description**: Retrieves all sub accounts in the system
* **Endpoint**: /api/customer/pvLookup/subAccts
* **HTTP Method**: ``GET``
* **Request PayLoad**:  No Payload
* **Response PayLoad**: ``SubAcct`` this returns an array of SubAcct objects
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error


#### Allows you to retrieve customers by search parameters
* **Description**: Retrieves customers based on search parameters
* **Endpoint**: /api/customer/pvLookup/customersByParms?parms={parms}&sortBy={sortBy}
* **HTTP Method**: ``GET``
* **Request PayLoad**:  No Payload
* **Response PayLoad**: ``Customer`` this returns an array of Customer objects
* **Online Help**: [Help]()
* **Action Result**: 200 for success, everything else is an error

**Query Parameters**

You can pass parameters for searching for by passing the parms query parameter to the service.  The parms query string parameter is a delimited string that holds your various search criteria.  The general format of this is below:

	http://myserver/api/customer/pvLookup/customerByParms?parms=CUSTID|{custID};NAME|{name};BILLADDR1|{billAddr1};BILLCITY|{billCity};BILLSTATE|{billState};BILLZIP|{billZip};PHONE|{phone};STATUS|{status};

The delimiters are as follows:
- the Pipe (|) character separates names from values.  
- A semicolon separates search fields
- You can add a percent sign (%) as a wild card

Example: If I wanted to search for all customers that have a custID that starts with a "C" I would do a query string as follows

    http://myserver/api/customer/pvLookup/customerByParms?parms=CUSTID|C%

If I wanted to search for all customers that have a custID that starts with a "C3" in the bill zipcode of "90277", I would do the following:

    http://myserver/api/customer/pvLookup/customerByParms?parms=CUSTID|C3%;BILLZIP=90277