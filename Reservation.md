Wrapper for the Reservation SObject in salesforce. Includes attached Lead, Contact, and Service Reservations.
Has methods to set Lead, Contact, and Service Reservations.

## Example
```javascript
const reservation = new Reservation()
```
## Constructor
Reservation()

## Instance properties
Inherits properties from its parent, [SObject](https://github.com/booker25/js-sdk/wiki/SObject).
- **serviceReservations**: A list of [ServiceReservation](https://github.com/booker25/js-sdk/wiki/ServiceReservation) that have been added to this reservation.

## Instance methods
Inherits methods from its parent, [SObject](https://github.com/booker25/js-sdk/wiki/SObject).
### setResource
Syntax
```javascript
setResource(resource)
```
**Parameters**
- `resource` The [Resource](https://github.com/booker25/js-sdk/wiki/Resource) to attach this reservation to.

**Return value**:
This reservation

**Description**
Sets the resource field on reservation.

***

### getResource
Syntax
```javascript
getResource()
```
**Return value**:
The [Resource](https://github.com/booker25/js-sdk/wiki/Resource) of the reservation.

**Description**
Gets the currently set [Resource](https://github.com/booker25/js-sdk/wiki/Resource) of the reservation

***

### setStartDatetime
Syntax
```javascript
setStartDatetime(startDatetime)
```
**Parameters**
- `startDatetime` The Datetime to set the Start Datetime to.

**Return value**:
This reservation

**Description**
Sets the Start Datetime of the reservation in GMT.

***

### getStartDatetime
Syntax
```javascript
getStartDatetime()
```

**Return value**:
This reservations start date time

**Description**
Gets the Start Datetime of the reservation in GMT.

***

### setEndDatetime
Syntax
```javascript
setEndDatetime(startDatetime)
```
**Parameters**
- `startDatetime` The Datetime to set the End Datetime to.

**Return value**:
This reservation

**Description**
Sets the End Datetime of the reservation in GMT.

***

### getEndDatetime
Syntax
```javascript
getEndDatetime()
```

**Return value**:
This reservations end date time

**Description**
Gets the end Datetime of the reservation in GMT.

***

### setContact
Syntax
```javascript
setContact(contact)
```
**Parameters**
- `contact` The[Contact](https://github.com/booker25/js-sdk/wiki/Contact) to attach to the reservation.

**Return value**:
This reservation

**Description**
Sets a contact to be attached to this reservation. This contact will either be linked through reservation contact or through the contact lookup. This can be configured in salesforce. The contact will be duplicate checked and the existing contact will be linked instead if already found.

***

### setLead
Syntax
```javascript
setLead(lead)
```
**Parameters**
- `lead` The[Lead](https://github.com/booker25/js-sdk/wiki/Lead) to attach to the reservation.

**Return value**:
This reservation

**Description**
Sets a lead to be attached to this reservation. This lead will be linked through the lead lookup. The lead will be duplicate checked and the existing lead will be linked instead if already found.

***

### addService
Syntax
```javascript
addService(service, quantity)
```
**Parameters**
- `service` The[Service](https://github.com/booker25/js-sdk/wiki/Service) to attach to the reservation.
- `quantity` The quantity that you want to reserve with this reservation

**Return value**:
The [ServiceReservation](https://github.com/booker25/js-sdk/wiki/ServiceReservation) that has been attached to the reservation.

**Description**
Creates a service reservation and attaches it to the reservation.

***
> Note: Coming soon
### addReservationContact
Syntax
```javascript
addReservationContact(reservationContactSObject)
```
**Parameters**
- `reservationContactSObject` Object representing the reservation contact to attach to the reservation. Should be a simple sObject containing fieldName: fieldValue key: value pairs.

**Description**
Adds the given reservation contact to the reservation sObject.

***
> Note: Coming soon
### addRelatedRecord
Syntax
```javascript
addRelatedRecord(relatedSObjectName, relatedSObject)
```
**Parameters**
- `relatedSObjectName` Salesforce API name of the related sObject. sObject has to be a junction configured in Booker25. 
- `relatedSObject` Object representing the related sObject to attach to the reservation. Should be a simple sObject containing fieldName: fieldValue key: value pairs.

**Description**
Adds the given related record to the reservation sObject.

***
> Note: Coming soon
### removeReservationContact
Syntax
```javascript
removeReservationContact(reservationContactSObject)
```
**Parameters**
- `reservationContactSObject` Object representing the reservation contact to remove from the reservation. Should have at least the Id property.

**Description**
Removes the given reservation contact from the reservation sObject.

***
> Note: Coming soon
### removeRelatedRecord
Syntax
```javascript
addRelatedRecord(relatedSObjectName, relatedSObject)
```
**Parameters**
- `relatedSObjectName` Salesforce API name of the related sObject. sObject has to be a junction configured in Booker25. 
- `relatedSObject` Object representing the related sObject to remove from the reservation. Should have at least the Id property.

**Description**
Removes the given related record from the reservation sObject.