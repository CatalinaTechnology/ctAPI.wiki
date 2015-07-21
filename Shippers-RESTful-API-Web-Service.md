##Shippers Web Service
### Payloads

The below objects define various payloads used by the AR web service.

* [ShipperScreen](https://github.com/CatalinaTechnology/ctAPI/wiki/Shipper-Screen-Payload)
* [ShipperHeader](https://github.com/CatalinaTechnology/ctAPI/wiki/ShipperHeader-Payload)
* [ShipperLine](https://github.com/CatalinaTechnology/ctAPI/wiki/ShipperLine-Payload)
* [SOShipMisc](https://github.com/CatalinaTechnology/ctAPI/wiki/SOShipMisc-Payload)
* [SOShipPayments](https://github.com/CatalinaTechnology/ctAPI/wiki/SOShipPayments-Payload)
* [SOShipTax](https://github.com/CatalinaTechnology/ctAPI/wiki/SOShipTax-Payload)
* [Vendor](https://github.com/CatalinaTechnology/ctAPI/wiki/Vendor-Payload)
* [Customer](https://github.com/CatalinaTechnology/ctAPI/wiki/Customer-Payload)
* [Address](https://github.com/CatalinaTechnology/ctAPI/wiki/Address-Payload)
* [POAddress](https://github.com/CatalinaTechnology/ctAPI/wiki/POAddress-Payload)
* [Country](https://github.com/CatalinaTechnology/ctAPI/wiki/Country-Payload)
* [State](https://github.com/CatalinaTechnology/ctAPI/wiki/State-Payload)
* [PJPENT](https://github.com/CatalinaTechnology/ctAPI/wiki/PJPENT-Payload)
* [Salesperson](https://github.com/CatalinaTechnology/ctAPI/wiki/SalesPerson-Payload)

## Shipper Management

#### Get Shipper Screen
* **Description**: Will retrieve a shipper given the ShipperID
* **Endpoint**: /api/shipper/screen/{shipperID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``ShipperScreen``
* **Online Help**: [Help]()

#### Save a new Shipper Screen
* **Description**: Will create a new shipper screen based on the Request Payload
* **Endpoint**: /api/shipper/screen
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``ShipperScreen``
* **Response PayLoad**: ``ShipperScreen``
* **Online Help**: [Help]()

#### Update an existing Shipper Screen
* **Description**: Will an existing shipper screen based on the Request Payload
* **Endpoint**: /api/shipper/screen
* **HTTP Method**: ``PUT``
* **Request PayLoad**: ``ShipperScreen``
* **Response PayLoad**: ``ShipperScreen``
* **Online Help**: [Help]()

#### Get Shipper Header
* **Description**: Will retrieve a shipper Header given the ShipperID
* **Endpoint**: /api/shipper/{shipperID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``ShipperHeader``
* **Online Help**: [Help]()

#### Get Shipper Lines
* **Description**: Will retrieve a shipper Header given the ShipperID (and the optional lineRef)
* **Endpoint**: /api/shipper/{shipperID}/shipperLines/{lineRef}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``ShipperLine[]``
* **Online Help**: [Help]()


### Template Creation
#### Create a shipper screen from template
* **Description**: Will create a shipper screen object based on the template passed
* **Endpoint**: /api/shipper/templates/getNewScreen
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``ShipperScreen``
* **Response PayLoad**: ``ShipperScreen``
* **Online Help**: [Help]()

#### Create a shipper header from template
* **Description**: Will create a shipper header object based on the template passed
* **Endpoint**: /api/shipper/templates/getNewSOShipHeader
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``ShipperHeader``
* **Response PayLoad**: ``ShipperHeader``
* **Online Help**: [Help]()

#### Create a shipper line item from template
* **Description**: Will create a shipper line item object based on the template passed
* **Endpoint**: /api/shipper/templates/getNewSOShipLine
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``ShipperLine``
* **Response PayLoad**: ``ShipperLine``
* **Online Help**: [Help]()

#### Create a shipper misc charges from template
* **Description**: Will create a shipper misc charges object based on the template passed
* **Endpoint**: /api/shipper/templates/getNewSOShipMisc
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``SOShipMisc``
* **Response PayLoad**: ``SOShipMisc``
* **Online Help**: [Help]()

#### Create a shipper payments from template
* **Description**: Will create a shipper payments object based on the template passed
* **Endpoint**: /api/shipper/templates/getNewSOShipPayments
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``SOShipPayments``
* **Response PayLoad**: ``SOShipPayments``
* **Online Help**: [Help]()


#### Create a shipper tax from template
* **Description**: Will create a shipper tax object based on the template passed
* **Endpoint**: /api/shipper/templates/getNewSOShipTax
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``SOShipPayments``
* **Response PayLoad**: ``SOShipPayments``
* **Online Help**: [Help]()


### PV Lookups
PV Lookups are a way to retrieve lists of values used to fill in various fields. Each field in the PV lookup is right wildcarded. Meaning you can put a partial word in and the system will use the left most characters for a partial word search.

#### Retrieve Vendors
* **Description**: Retrieve vendors based on partial word search {vendID}
* **Endpoint**: /api/shipper/pvLookup/vendors?vendID={vendID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``Vendor[]``
* **Online Help**: [Help]()


#### Retrieve Customers
* **Description**: Retrieve customers based on partial word search {custID}
* **Endpoint**: /api/shipper/pvLookup/customers?custID={custID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``Customer[]``
* **Online Help**: [Help]()


#### Retrieve Shipto Addresses for a Customer
* **Description**: Retrieve countries based on custID and optional partial word search shipToID
* **Endpoint**: /api/shipper/pvLookup/soAddresses?CustID={CustID}&shipToID={shipToID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``Address[]``
* **Online Help**: [Help]()

#### Retrieve Countries
* **Description**: Retrieve countries based on partial word search {countryID}
* **Endpoint**: /api/shipper/pvLookup/countries?countryID={countryID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``Country[]``
* **Online Help**: [Help]()


#### Retrieve States
* **Description**: Retrieve countries based on partial word search {stateprovID}
* **Endpoint**: /api/shipper/pvLookup/states?stateprovID={stateprovID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``State[]``
* **Online Help**: [Help]()


#### Retrieve PO Addresses for a vendor
* **Description**: Retrieve countries based on vendID and optional partial word search ordFromID
* **Endpoint**: /api/shipper/pvLookup/poAddresses?vendID={vendID}&ordFromID={ordFromID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``POAddress[]``
* **Online Help**: [Help]()


#### Retrieve Tasks
* **Description**: Retrieve countries based on projectID and optional partial word search entityID
* **Endpoint**: /api/shipper/pvLookup/tasks?projectID={projectID}&entityID={entityID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``PJPENT[]``
* **Online Help**: [Help]()

#### Retrieve Sales People
* **Description**: Retrieve sales people based on partial word search slsPerID
* **Endpoint**: /api/shipper/pvLookup/salesPersons?slsperID={slsperID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``Salesperson[]``
* **Online Help**: [Help]()