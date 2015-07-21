##Shippers Web Service
### Payloads

The below objects define various payloads used by the AR web service.

* [ShipperScreen](https://github.com/CatalinaTechnology/ctAPI/wiki/Shipper-Screen-Payload)
* [ShipperHeader](https://github.com/CatalinaTechnology/ctAPI/wiki/ShipperHeader-Payload)
* [ShipperLine](https://github.com/CatalinaTechnology/ctAPI/wiki/ShipperLine-Payload)
* [SOShipMisc](https://github.com/CatalinaTechnology/ctAPI/wiki/SOShipMisc-Payload)
* [SOShipPayments](https://github.com/CatalinaTechnology/ctAPI/wiki/SOShipPayments-Payload)
* [SOShipTax](https://github.com/CatalinaTechnology/ctAPI/wiki/SOShipTax-Payload)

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
