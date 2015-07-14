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

#### Retrieve an ARSetup field
* **Description**: Retrieve an ARSetup field given the fieldname passed
* **Endpoint**: /api/invoiceAndMemo/arSetupValue/{fieldName}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``string`` object returned
* **Online Help**: [Help]()

#### Get a new invoice and memo screen object based on a template
* **Description**: Will create an Invoice and memo screen object, filling in defaults of fields not passed in the template.  NOTE:  nothing will be saved to the database.  This is just to create an object with default values.
will be set on fields not sent. 
* **Endpoint**: /api/invoiceAndMemo/templates/getNewScreen
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``InvoiceAndMemo.Screen``
* **Response PayLoad**: ``InvoiceAndMemo.Screen`` object returned with defaults created
* **Online Help**: [Help]()

#### Get a new ARDoc object based on a template
* **Description**: Will create an Invoice and memo ARDoc object, filling in defaults of fields not passed in the template.  NOTE:  nothing will be saved to the database.  This is just to create an object with default values.
will be set on fields not sent. 
* **Endpoint**: /api/invoiceAndMemo/templates/getNewARDoc
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``ARDoc``
* **Response PayLoad**: ``ARDoc`` object returned with defaults created
* **Online Help**: [Help]()

#### Get a new ARTran object based on a template
* **Description**: Will create an Invoice and memo ARTran object, filling in defaults of fields not passed in the template.  NOTE:  nothing will be saved to the database.  This is just to create an object with default values.
will be set on fields not sent. 
* **Endpoint**: /api/invoiceAndMemo/templates/getNewARTran
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``ARTran ``
* **Response PayLoad**: ``ARTran `` object returned with defaults created
* **Online Help**: [Help]()

#### Get a new Batchobject based on a template
* **Description**: Will create an Invoice and memo Batchobject, filling in defaults of fields not passed in the template.  NOTE:  nothing will be saved to the database.  This is just to create an object with default values.
will be set on fields not sent. 
* **Endpoint**: /api/invoiceAndMemo/templates/getNewBatch
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``Batch``
* **Response PayLoad**: ``Batch`` object returned with defaults created
* **Online Help**: [Help]()


### PV Lookups
PV Lookups are a way to retrieve lists of values used to fill in various fields. Each field in the PV lookup is right wildcarded. Meaning you can put a partial word in and the system will use the left most characters for a partial word search.


#### Retrieve existing Batches
* **Description**: Retrieves existing Invoice and Memo Batches given batNbr passed
* **Endpoint**: /api/invoiceAndMemo/pvLookup/batch?batNbr={batNbr}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``Batch`` array of objects returned
* **Online Help**: [Help]()

#### Retrieve existing ARTran records
* **Description**: Retrieves existing Invoice and Memo ARTrans records given the batNbr and refNbr, and tranType
* **Endpoint**: /api/invoiceAndMemo/pvLookup/ARTrans?batNbr={batNbr}&refnbr={refnbr}&tranType={tranType}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``ARTran`` array of objects returned
* **Online Help**: [Help]()

#### Retrieve existing Customers
* **Description**: Retrieves existing Invoice and Memo Customers given custID passed
* **Endpoint**: /api/invoiceAndMemo/pvLookup/customers?custID={custID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``customer`` array of objects returned
* **Online Help**: [Help]()

#### Retrieve existing Terms
* **Description**: Retrieves existing Invoice and Memo Terms given termsID passed
* **Endpoint**: /api/invoiceAndMemo/pvLookup/terms?termsID={termsID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``Terms`` array of objects returned
* **Online Help**: [Help]()


#### Retrieve existing SalesPeople 
* **Description**: Retrieves existing Invoice and Memo Salespeople given slsperID passed
* **Endpoint**: /api/invoiceAndMemo/pvLookup/salesPersons?slsperID={slsperID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``Salesperson`` array of objects returned
* **Online Help**: [Help]()


#### Retrieve existing tasks
* **Description**: Retrieves existing Invoice and Memo Salespeople given slsperID passed
* **Endpoint**: /api/invoiceAndMemo/pvLookup/tasks?projectID={projectID}&entityID={entityID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``PJPENT`` array of objects returned
* **Online Help**: [Help]()


#### Retrieve existing taxCats
* **Description**: Retrieves existing Invoice and Memo taxCats given CatId passed
* **Endpoint**: /api/invoiceAndMemo/pvLookup/taxCats?CatId={CatId}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``SlsTaxCat`` array of objects returned
* **Online Help**: [Help]()


#### Retrieve existing taxIDs
* **Description**: Retrieves existing Invoice and Memo taxCats given CatId passed
* **Endpoint**: /api/invoiceAndMemo/pvLookup/taxIDs?taxID={taxID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``SalesTax`` array of objects returned
* **Online Help**: [Help]()



#### Retrieve existing acctXrefs
* **Description**: Retrieves existing Invoice and Memo acctXrefs given acctpassed
* **Endpoint**: /api/invoiceAndMemo/pvLookup/acctXrefs?acct={acct}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``AcctXref`` array of objects returned
* **Online Help**: [Help]()


#### Retrieve existing subXrefs
* **Description**: Retrieves existing Invoice and Memo subXrefs given sub
* **Endpoint**: /api/invoiceAndMemo/pvLookup/subXrefs?sub={sub}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``SubXref`` array of objects returned
* **Online Help**: [Help]()

