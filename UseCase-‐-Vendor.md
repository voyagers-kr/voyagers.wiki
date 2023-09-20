# UseCase of Commerce Vender

***

### Vendor
**Vendor can CRUD own information**
* Name, Phone, Email, Address, isRep, BrandId, CreatedAt, UpdatedAt

### Brand
**Vender can CRUD Brand information**
* Name, Description, License
* Account: Number, Holder, Bank, CreatedAt, UpdatedAt

**Vendor can CRUD Item**
* Category, Price, Name, Description, Quantity, Size, BrandId, CreatedAt, UpdatedAt

## Order
**Vendor can RU Order**
* OrderStatus, CreatedAt, UpdatedAt, CustomerId, ItemId, ItemQuantity, ItemSize
* History: HistoryStatus, CreatedAt
