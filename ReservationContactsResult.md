Object containing the results of a [ReservationContactsRequest](https://github.com/GoMeddo/js-sdk/wiki/ReservationContactsRequest), including methods to get the all or individual reservation contacts.

## Example
```javascript
const reservationContactsResult = gm.buildReservationContactsRequest()
   .withReservation("a0jWy0000003CxVIAU")
   .getResults()
```

***

## Instance methods

### getReservationContactIds
Syntax
```javascript
getReservationContactIds()
```

**Return value**:
A list of reservation contacts Ids.

**Description**

Gets a list of reservation contacts Ids in the result.

***

### numberOfReservationContacts
Syntax
```javascript
numberOfReservationContacts()
```

**Return value**:
The number of reservation contacts in the result.

**Description**

Gets the number of reservation contacts in the result.

***

### getReservationContact
Syntax
```javascript
getReservationContact(idOrName)
```
**Parameters**:
- `idOrName`
The Id or the Name of the reservation contact to retrieve.

**Return value**:
A single [ReservationContact](https://github.com/GoMeddo/js-sdk/wiki/ReservationTimeSlot) object or `undefined`

**Description**

Get a reservation contact based on its Id or Name.