# Structure

## Doctypes
### Shareholder DocType
This doctype registers shareholders. Address, Contact information are to be included.
A list of linked shares shall be included.

### Share Class DocType
This doctype is a list of all the class of shares and a description of them.


### Share DocType
This registers the name of the shares, and share class, as well as which account will they be registered to by default.

### Share Issue
A Share issue keeps a record of an amount of shares issued, the nominal value in company currency.  Once "issued", the shares can then be sold to companies or individuals.
The print format shall reflect the structure of a share.

### Share Transaction
This registers the sale or purchase back of issued shares to a specific shareholder. Several shares can be sold to one shareholder, across multiple transactions. The bank account is indicated, and a Journal entry is created once the share transaction is validated.  User can then use this Journal / Bank Entry to reconcile bank account information.
The print format for each transaction will be in the form of a shares certificate, where one numbered certificate shows how many shares the certificate represents.

In cases where a transaction is made between a shareholder and another entity / person then the transaction can reflect this, for example: title split, where user enters how many new titles shall be created from the originating title transaction. Title combination, where several separate titles are chosen to be combined into one single share transaction reflecting a single new owner.

#### Shareholder Registration Book (Report)
This report shows which shareholders have purchased which shares as per the transaction registry.
 
### Shareholder General Assembly Meeting DocType
Serialized DocTypes with the following fields
1. Title
2. Date
3. Meeting Minutes - Notes
4. Motions

### Shareholder General Assembly Meeting Motion
This DocType is a child table. Each motion in a meeting can be created akin to a task in a project. The motion itself shall have link field to a shareholder, which will pull the amount of shares owned as per valid share transactions, and a selection field of Yes or No. As votes are recorded, the motion reflects a passing or losing grade.  Status changes to Approved or Denied once finished. This will depend also on the configuration of how votes will be tallied for the motions as per configuration of the software.

### 
