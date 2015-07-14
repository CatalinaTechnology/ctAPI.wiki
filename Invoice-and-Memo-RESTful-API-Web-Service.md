## Invoice and Memo Web Service

### Payload objects

The below objects define various payloads used by the customers web service.

* [InvoiceAndMemo.Screen](https://github.com/CatalinaTechnology/ctAPI/wiki/InvoiceAndMemo.Screen-Payload)
* [ARTran](https://github.com/CatalinaTechnology/ctAPI/wiki/ARTran-Payload)
* [Batch](https://github.com/CatalinaTechnology/ctAPI/wiki/AR-Batch-Payload)
* [Customer](https://github.com/CatalinaTechnology/ctAPI/wiki/Customer-Payload)
* [PGPROJ](https://github.com/CatalinaTechnology/ctAPI/wiki/PJPROJ-Payload)
* [PJPENT](https://github.com/CatalinaTechnology/ctAPI/wiki/PJPENT-Payload)
* [AcctXref](https://github.com/CatalinaTechnology/ctAPI/wiki/AcctXref-Payload)
* [SNote](https://github.com/CatalinaTechnology/ctAPI/wiki/Snote-Payload)
* [SubXRef](https://github.com/CatalinaTechnology/ctAPI/wiki/SubXref-Payload)
* [Terms](https://github.com/CatalinaTechnology/ctAPI/wiki/Terms-Payload)



### Invoice and Memo based functions

#### Retrieve an existing Invoice and Memo Screen
* **Description**: Retrieves an existing Invoice and Memo screen based on the batNbr passed
* **Endpoint**: /api/invoiceAndMemo/screen/{batNbr}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``InvoiceAndMemo.Screen`` object returned
* **Online Help**: [Help]()


#### Retrieve an existing Batch given the batNbr
* **Description**: Retrieves an existing Invoice and Memo screen based on the batNbr passed
* **Endpoint**: /api/invoiceAndMemo/batch/{batNbr}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``Batch`` object returned
* **Online Help**: [Help]()

#### Save a new invoice and memo screen
* **Description**: This will create a new invoice and memoscreen in SL based on the screen passed.  Defaults will be set on fields not sent. 
* **Endpoint**: /api/invoiceAndMemo/screen
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``InvoiceAndMemo.Screen``
* **Response PayLoad**: ``InvoiceAndMemo.Screen`` object returned with defaults created
* **Online Help**: [Help]()


#### Update an existing invoice and memo screen
* **Description**: This will update an existing invoice and memo screen in SL based on the screen passed.  Defaults will be set on fields not sent. 
* **Endpoint**: /api/invoiceAndMemo/screen
* **HTTP Method**: ``PUT``
* **Request PayLoad**: ``InvoiceAndMemo.Screen``
* **Response PayLoad**: ``InvoiceAndMemo.Screen`` object returned with defaults created
* **Online Help**: [Help]()



### PV Lookups

#### Retrieve an existing ARTran given the batNbr and refNbr, and tranType
* **Description**: Retrieves an existing Invoice and Memo screen based on the batNbr passed
* **Endpoint**: /api/invoiceAndMemo/ARTran?batNbr={batNbr}&refnbr={refnbr}&tranType={tranType}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``ARTran`` array of objects returned
* **Online Help**: [Help]()