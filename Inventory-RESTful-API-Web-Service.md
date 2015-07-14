## Inventory Web Service
### Inventory Methods

#### Retrieve the inventory screen
* **Description**: Retrieves the inventory screen based on the invtID
* **Endpoint**: api/Inventory/screen/{invtID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``InventoryItems.Screen[]``
* **Online Help**: [Help]()

#### Save Inventory Screen
* **Description**: Saves a new inventory screen based on the passed InventoryItem payload
* **Endpoint**: api/Inventory/screen
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``InventoryItems.Screen``
* **Response PayLoad**: ``InventoryItems.Screen``
* **Online Help**: [Help]()

#### Validate an inventory screen object.
* **Description**: Validate the inventory screen object.  NOTE:  this will just validate the ``InventoryItems.Screen`` object without saving to the database.
* **Endpoint**: api/Inventory/screen/validate
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``InventoryItems.Screen``
* **Response PayLoad**: ``InventoryItems.Screen``
* **Online Help**: [Help]()

#### Update Inventory Screen
* **Description**: Updates an existing inventory screen based on the passed InventoryItem.Screen payload
* **Endpoint**: api/Inventory/screen
* **HTTP Method**: ``POST``
* **Request PayLoad**: ``InventoryItems.Screen``
* **Response PayLoad**: ``InventoryItems.Screen``
* **Online Help**: [Help]()


#### Retrieve the inventory Item
* **Description**: Retrieves the inventory item based on the invtID  (this is used as a quick method to grab the Inventory Item without the whole screen)
* **Endpoint**: api/Inventory/{invtID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No Payload
* **Response PayLoad**: ``InventoryItem``
* **Online Help**: [Help]()


### PV Lookups
PV Lookups are a way to retrieve lists of values used to fill in various fields.  Each field in the PV lookup is right wildcarded.  Meaning you can put a partial word in and the system will use the left most characters for a partial word search.

#### Retrive InventoryADG Records by InvtID
* **Description**: Retrive InventoryADG Records by InvtID
* **Endpoint**: api/Inventory/pvLookup/InventoryADG?invtID={InvtID}
* **HTTP Method**: ``GET``
* **Request PayLoad**: No PayLoad
* **Response PayLoad**: ``InventoryADG[]``
* **Online Help**: [Help]()

#### Retrieve product Classes by ClassID
* **Description**: Retrieve product Classes by ClassID
* **Endpoint**: api/Inventory/pvLookup/productClass?id={ClassID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``ProductClass[] ``
* **Online Help**: [Help]()

#### retrieve StkUnits by invtID and classID
* **Description**: retrieve StkUnits by invtID and classID
* **Endpoint**: api/Inventory/pvLookup/stkUnits?invtID={invtID}&classID={classID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``INUnit[] ``
* **Online Help**: [Help]()

#### retrieve soUnits by invtID, classID, and stkUnit
* **Description**: retrieve soUnits by invtID, classID, and stkUnit
* **Endpoint**: api/Inventory/pvLookup/soUnits?invtID={invtID}&classID={classID}&stkUnit={stkUnit}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``INUnit[] ``
* **Online Help**: [Help]()

#### retrieve poUnits by invtID, classID, and stkUnit
* **Description**: retrieve poUnits by invtID, classID, and stkUnit
* **Endpoint**: api/Inventory/pvLookup/poUnits?invtID={invtID}&classID={classID}&stkUnit={stkUnit}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``INUnit[] ``
* **Online Help**: [Help]()

#### retrieve accounts by acct
* **Description**: retrieve accounts by acct
* **Endpoint**: api/Inventory/pvLookup/accounts?acct={acct}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``Account[] ``
* **Online Help**: [Help]()

#### retrieve subAccounts by sub
* **Description**: retrieve subAccounts by sub
* **Endpoint**: api/Inventory/pvLookup/subAccounts?sub={sub}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``SubAcct[] ``
* **Online Help**: [Help]()

#### retrieve price classes by priceClassID
* **Description**: retrieve price classes by priceClassID
* **Endpoint**: api/Inventory/pvLookup/priceClasses?priceClassID={priceClassID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``PriceClass[] ``
* **Online Help**: [Help]()

#### retrieve mfg Classes by mfgClassID
* **Description**: retrieve mfg Classes by mfgClassID
* **Endpoint**: api/Inventory/pvLookup/mfgClasses?mfgClassID={mfgClassID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``BMMfgClass[] ``
* **Online Help**: [Help]()

#### Retrieve productLines by prodLineID
* **Description**: Retrieve productLines by prodLineID
* **Endpoint**: api/Inventory/pvLookup/productLines?prodLineID={prodLineID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``ProductLine[] ``
* **Online Help**: [Help]()

#### retrieve product managers by projMgrID
* **Description**: retrieve product managers by projMgrID
* **Endpoint**: api/Inventory/pvLookup/productMgrs?prodMgrID={prodMgrID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``ProdMgr[] ``
* **Online Help**: [Help]()

#### retrieve materialTypes by materialType
* **Description**: retrieve materialTypes by materialType
* **Endpoint**: api/Inventory/pvLookup/materialTypes?materialType={materialType}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``SIMatlTypes[] ``
* **Online Help**: [Help]()

#### retrieve salesTax categories by catID
* **Description**: retrieve salesTax categories by catID
* **Endpoint**: api/Inventory/pvLookup/salesTaxCats?catID={catID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``SlsTaxCat[] ``
* **Online Help**: [Help]()

#### retrieve vendors by vendID
* **Description**: retrieve vendors by vendID
* **Endpoint**: api/Inventory/pvLookup/vendors?vendID={vendID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``Vendor[] ``
* **Online Help**: [Help]()

#### retrieve INDfltSites by invtID
* **Description**: retrieve INDfltSites by invtID
* **Endpoint**: api/Inventory/pvLookup/INDfltSites?invtID={invtID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``INDfltSites[] ``
* **Online Help**: [Help]()

#### retrieve buyers based on buyer
* **Description**: retrieve buyers based on buyer
* **Endpoint**: api/Inventory/pvLookup/buyers?buyer={buyer}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``SIBuyer[] ``
* **Online Help**: [Help]()

#### retrieve demands based on demandID
* **Description**: retrieve demands based on demandID
* **Endpoint**: api/Inventory/pvLookup/demands?demandID={demandID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``IRDemHeader[] ``
* **Online Help**: [Help]()

#### retrieve lead times based on leadTimeID
* **Description**: retrieve lead times based on leadTimeID
* **Endpoint**: api/Inventory/pvLookup/leadTimes?leadTimeID={leadTimeID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``public IHttpActionResult ``
* **Online Help**: [Help]()

#### retrieve moveClasses based on moveClass
* **Description**: retrieve moveClasses based on moveClass
* **Endpoint**: api/Inventory/pvLookup/moveClasses?moveClass={moveClass}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``PIMoveCl[] ``
* **Online Help**: [Help]()

#### retrieve cycles based on cycleID
* **Description**: retrieve cycles based on cycleID
* **Endpoint**: api/Inventory/pvLookup/cycles?cycleID={cycleID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``PICycle[] ``
* **Online Help**: [Help]()

#### retrieve ABCCodes based on ABCCode
* **Description**: retrieve ABCCodes based on ABCCode
* **Endpoint**: api/Inventory/pvLookup/abcCodes?ABCCode={ABCCode}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``PIABC[] ``
* **Online Help**: [Help]()

#### retrieve sites based on siteID
* **Description**: retrieve sites based on siteID
* **Endpoint**: api/Inventory/pvLookup/sites?siteID={siteID}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``Site[] ``
* **Online Help**: [Help]()

#### retrieve bins based on siteID and whseLoc
* **Description**: retrieve bins based on siteID and whseLoc
* **Endpoint**: api/Inventory/pvLookup/bins?siteID={siteID}&whseLoc={whseLoc}
* **HTTP Method**: ``GET``
* **Request Payload**: No Payload
* **Response Payload**: ``LocTable[] ``
* **Online Help**: [Help]()

