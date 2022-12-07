> **Note**  
> Coming soon

Object that allows you to add different filters before sending a request for reservations to the Booker25 salesforce Rest API.

## Example
```javascript
const reservationResult = b25.buildReservationRequest()
   .includeAllResourcesAt(sfId1, sfId2)
   .withType('Event')
   .withStatus('Completed')
   .withContact(new Contact('Booker25', 'App', 'example@example.com'))
   .withEndDatetimeAfter(new Date())
   .getResults()
```

***

### withIds
Syntax
```javascript
withIds(sfId1)
withIds(sfId1, sfId2)
withIds(sfId1, sfId2, /* … ,*/ sfIdN)
```
**Parameters**:
- `sfIdN`
The Ids of the reservations you want to retrieve.

**Return value**:
The updated reservation request.

**Description**

Only return reservations with the specified ids.

***

### withType
Syntax
```javascript
withType(sfIdOrName1)
withType(sfIdOrName1, sfIdOrName2)
withType(sfIdOrName1, sfIdOrName2, /* … ,*/ sfIdOrNameN)
```
**Parameters**:
- `sfIdOrNameN`
The Ids/Names of the reservation types you want to filter on.

**Return value**:
The updated reservation request.

**Description**

Only return reservations of the specified types.

***

### withStatus
Syntax
```javascript
withStatus(sfIdOrName1)
withStatus(sfIdOrName1, sfIdOrName2)
withStatus(sfIdOrName1, sfIdOrName2, /* … ,*/ sfIdOrNameN)
```
**Parameters**:
- `sfIdOrNameN`
The Ids/Names of the reservation statuses you want to filter on.

**Return value**:
The updated reservation request.

**Description**

Only return reservations with the specified statuses

***

### includeAdditionalField
Syntax
```javascript
includeAdditionalField(fieldname)
```
**Parameters**:
- `fieldname`
The fieldname of a field in salesforce on reservation you want to be returned from the request

**Return value**:
The updated reservation request.

**Description**

Add this field to the list of fields requested from the salesforce endpoint.

***

### includeAdditionalFields
Syntax
```javascript
includeAdditionalFields(fieldnameList)
```
**Parameters**:
- `fieldnameList`
The fieldnames of fields in salesforce on reservation you want to be returned from the request

**Return value**:
The updated reservation request.

**Description**

Add these fields to the list of fields requested from the salesforce endpoint.

***

### getResults
Syntax
```javascript
await getResults()
```

**Return value**:
A [ReservationResult](https://github.com/booker25/js-sdk/wiki/ReservationResult) object with the reservations matching the request.

**Description**

`async` Calls the booker25 APIs to construct the requested reservations.