Wrapper for the Reservation SObject in salesforce. Includes attached Lead, Contact, and Service Reservations.
Has methods to set Lead, Contact, and Service Reservations.

## Example
```javascript
const reservation = new Reservation()
```
## Constructor
Reservation()

## Instance properties
Inherits properties from its parent, [SObject](https://github.com/GoMeddo/js-sdk/wiki/SObject).
- **serviceReservations**: A list of [ServiceReservation](https://github.com/GoMeddo/js-sdk/wiki/ServiceReservation) that have been added to this reservation.

## Instance methods
Inherits methods from its parent, [SObject](https://github.com/GoMeddo/js-sdk/wiki/SObject).
### setResource
Syntax
```javascript
setResource(resource)
```
**Parameters**
- `resource` The [Resource](https://github.com/GoMeddo/js-sdk/wiki/Resource) to attach this reservation to.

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
The [Resource](https://github.com/GoMeddo/js-sdk/wiki/Resource) of the reservation.

**Description**
Gets the currently set [Resource](https://github.com/GoMeddo/js-sdk/wiki/Resource) of the reservation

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
- `contact` The [Contact](https://github.com/GoMeddo/js-sdk/wiki/Contact) to attach to the reservation.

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
- `lead` The [Lead](https://github.com/GoMeddo/js-sdk/wiki/Lead) to attach to the reservation.

**Return value**:
This reservation

**Description**
Sets a lead to be attached to this reservation. This lead will either be linked through reservation contact or through the lead lookup. This can be configured in salesforce. The lead will be duplicate checked and the existing lead will be linked instead if already found.

***

### addService
Syntax
```javascript
addService(service, quantity)
```
**Parameters**
- `service` The [Service](https://github.com/GoMeddo/js-sdk/wiki/Service) to attach to the reservation.
- `quantity` The quantity that you want to reserve with this reservation

**Return value**:
The [ServiceReservation](https://github.com/GoMeddo/js-sdk/wiki/ServiceReservation) that has been attached to the reservation.

**Description**
Creates a service reservation and attaches it to the reservation.

***

### addReservationContact
Syntax
```javascript
addReservationContact(reservationContactSObject)
```
**Parameters**
- `reservationContactSObject` [SObject](https://github.com/GoMeddo/js-sdk/wiki/SObject) representing the reservation contact to attach to the reservation. Fields can be set on the [SObject](https://github.com/GoMeddo/js-sdk/wiki/SObject).

**Description**
Adds the given reservation contact to the reservation sObject. Note: Only inserted into salesforce through the [updateReservation](https://github.com/GoMeddo/js-sdk/wiki/GoMeddo#updatereservation) method.

***
### addRelatedRecord
Syntax
```javascript
addRelatedRecord(relatedSObjectName, relatedSObject)
```
**Parameters**
- `relatedSObjectName` Salesforce API name of the related sObject. sObject has to be a junction configured in GoMeddo. 
- `relatedSObject` [SObject](https://github.com/GoMeddo/js-sdk/wiki/SObject) representing the related sObject to attach to the reservation. Fields can be set on the [SObject](https://github.com/GoMeddo/js-sdk/wiki/SObject)

**Description**
Adds the given related record to the reservation sObject. Note: Only inserted into salesforce through the [updateReservation](https://github.com/GoMeddo/js-sdk/wiki/GoMeddo#updatereservation) method.

***
### removeReservationContact
Syntax
```javascript
removeReservationContact(reservationContactSObject)
```
**Parameters**
- `reservationContactSObject` [SObject](https://github.com/GoMeddo/js-sdk/wiki/SObject) representing the reservation contact to remove from the reservation. Should have at least the id property set.

**Description**
Removes the given reservation contact from the reservation sObject. Note: Only removed from salesforce through the [updateReservation](https://github.com/GoMeddo/js-sdk/wiki/GoMeddo#updatereservation) method.

***
### removeRelatedRecord
Syntax
```javascript
addRelatedRecord(relatedSObjectName, relatedSObject)
```
**Parameters**
- `relatedSObjectName` Salesforce API name of the related sObject. sObject has to be a junction configured in GoMeddo. 
- `relatedSObject` [SObject](https://github.com/GoMeddo/js-sdk/wiki/SObject) representing the related sObject to remove from the reservation. Should have at least the id property set.

**Description**
Removes the given related record from the reservation sObject. Note: Only removed from salesforce through the [updateReservation](https://github.com/GoMeddo/js-sdk/wiki/GoMeddo#updatereservation) method.