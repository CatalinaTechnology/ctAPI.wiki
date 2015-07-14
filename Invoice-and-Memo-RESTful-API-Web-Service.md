## Invoice and Memo Web Service

### Payload objects

The below objects define various payloads used by the customers web service.

* [ARDoc](https://github.com/CatalinaTechnology/ctAPI/wiki/ARDoc-Payload)
* [ARScreen](https://github.com/CatalinaTechnology/ctAPI/wiki/AR-Screen-Payload)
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
* **Endpoint**: /api/invoiceAndMemo/screen/000136
* **HTTP Method**: ``GET``
* **Request PayLoad**: No payload
* **Response PayLoad**: ``InvoiceAndMemo.Screen`` object returned
* **Online Help**: [Help]()
