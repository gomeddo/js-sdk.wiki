Object that allows you to add different filters before sending a request for resources to the GoMeddo salesforce Rest API.

## Example
```javascript
const resourceResult = gm.buildResourceRequest()
   .includeAllResourcesAt(sfId1, sfId2)
   .withType(sfTypeId)
   .withAvailableSlotsBetween(startDatetime, endDatetime)
   .getResults()
```

***
## Instance methods
Inherits methods from its parent, [DimensionRecordRequest](https://github.com/GoMeddo/js-sdk/wiki/DimensionRecordRequest).
> For this method to return child resources the conditions need to also match the parent otherwise no records are returned.
### includeAllResourcesAt
Syntax
```javascript
includeAllResourcesAt(sfId1)
includeAllResourcesAt(sfId1, sfId2)
includeAllResourcesAt(sfId1, sfId2, /* … ,*/ sfIdN)
```
**Parameters**:
- `sfIdN`
The Ids of the resources you want to retrieve. Child resources will also be retrieved.

**Return value**:
The updated resource request.

**Description**

Filter for all resources passed through and all children of those resources.

***

> Multiple types are currently combined using an and condition so no records will be returned if this method is used with multiple ids. 
### withType
Syntax
```javascript
withType(sfId1)
withType(sfId1, sfId2)
withType(sfId1, sfId2, /* … ,*/ sfIdN)
```
**Parameters**:
- `sfIdN`
The Ids of the resource types you want to filter on.

**Return value**:
The updated resource request.

**Description**

Only return resources of the specified types

***

### withCondition
Syntax
```javascript
withCondition(conditionObject1)
withCondition(conditionObject1, conditionObject2)
withCondition(conditionObject1, conditionObject2, /* … ,*/ conditionObjectN)
```
**Parameters**:
- `conditionObjectN`
The condition(s) you want to filter on. Of type Condition.

**Return value**:
The updated resource request.

**Description**

Only return resources that match the conditions.
Multiple conditions will be combined using AND.

***

### includeAdditionalField
Syntax
```javascript
includeAdditionalField(fieldname)
```
**Parameters**:
- `fieldname`
The fieldname of a field in salesforce on resource you want to be returned from the request

**Return value**:
The updated resource request.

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
The fieldnames of fields in salesforce on resource you want to be returned from the request

**Return value**:
The updated resource request.

**Description**

Add these fields to the list of fields requested from the salesforce endpoint.

***

### withAvailableSlotsBetween
Syntax
```javascript
withAvailableSlotsBetween(startOfRange, endOfRange)
```
**Parameters**:
- `startOfRange`
The start of the range you want to retrieve the time-slots for.
- `endOfRange`
The end of the range you wan to retrieve the time-slots for.

**Return value**:
The updated resource request.

**Description**

Request on resources that are not fully booked between the two datetime.
The input datetimes are interpreted in GMT
When this is requested time-slots for the requested range are provided for each resource.

***

### includeServices
Syntax
```javascript
includeServices(includeServices)
includeServices(includeServices)
```
**Parameters**:
- `includeServices`
Boolean whether to include the services or not

**Return value**:
The updated resource request.

**Description**

Also fetch the services including slot for when the services are available
Only valid if `withAvailableSlotsBetween` has also been called.

***

### getResults
Syntax
```javascript
await getResults()
```

**Return value**:
A [ResourceResult](https://github.com/GoMeddo/js-sdk/wiki/ResourceResult) object with the resources matching the request.

**Description**

`async` Calls the GoMeddo APIs to construct the requested resources.