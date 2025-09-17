Object that allows you to add different filters before sending a request for timeslots to the GoMeddo Salesforce Rest API.

## Example
```javascript
const timeslotsResult = gm.buildTimeSlotsRequest(startDateTime, endDateTime)
    .withField("B25__Resource__c", "a0nWy0000000KWbIAM")
    .withField("B25__Resource__c", [resourceObj1, resourceObj2])
    .withDuration(120)
    .withInterval(30)
    .getResults()
```

***

### buildTimeSlotsRequest
```javascript
buildTimeSlotsRequest(startDateTime, endDateTime)
```
**Parameters**:
- `startDateTime`
A javascript `Date` object
- `endDateTime`
A javascript `Date` object

***

### withField
Syntax
```javascript
withField(fieldName, fieldValue)
```
**Parameters**:
- `fieldName`
The name of the field to add to the request.
- `fieldValue`
The value of the field which can be of types: `string`, `string[]`, `SObject`, `SObject[]`.

**Return value**:
The updated timeslots request.

**Description**

Add a field to the timeslot request.

**Examples**
```javascript
withField("B25__Resource__c", sfId)
withField("B25__Resource__c", sfObject)
withField("B25__Resource__c", [sfId1, sfId2, /* … ,*/ sfIdN])
withField("B25__Resource__c", [sfObject1, sfOject2, /* … ,*/ sfObjectN])
```

***

### withDuration
Syntax
```javascript
withDuration(duration)
```
**Parameters**:
- `duration`
The duration of the timeslot in minutes.

**Return value**:
The updated timeslots request.

**Description**

Set the duration of the timeslots.

***

### withInterval
Syntax
```javascript
withInterval(interval)
```
**Parameters**:
- `interval`
The interval between timeslots in minutes.

**Return value**:
The updated timeslots request.

**Description**

Set the interval for the timeslots.

***

### withJunctions
Syntax
```javascript
withJunctions(dimensionJunctionDefinition, dimensionsIds, requestedNumberOfJunctions)
```
**Parameters**:
- `dimensionJunctionDefinition`
The definition of the junction
- `dimensionsIds`
A list of dimensionIds
- `requestedNumberOfJunctions`
The required numbers of available junctions. 

**Return value**:
The updated timeslots request.

**Description**

Add a junction to the timeslots request.

**Junction Definition Object Example**

```javascript
{
    sObjectName: "B25__ReservationContact__c",
    relationshipName: "B25__Reservation_Contacts__r",
    dimensionLookup: "B25__Contact_Lookup__c"
}
```

**Examples**

```javascript
withJunctions(dimensionJunctionDefinition, [sfId1, sfId2])
withJunctions(dimensionJunctionDefinition, [sfId1, sfId2, sfId3], 2)
```

***


### getResults
Syntax
```javascript
await getResults()
```

**Return value**:
A [TimeSlotsResult](https://github.com/GoMeddo/js-sdk/wiki/TimeSlotsResult) object with the timeslots matching the request.

**Description**

`async` Calls the GoMeddo APIs to construct the requested timeslots.