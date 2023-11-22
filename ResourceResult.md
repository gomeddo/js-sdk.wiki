Object containing the results of a [ResourceRequest](https://github.com/GoMeddo/js-sdk/wiki/ResourceRequest) including methods to get the individual resources.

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
Inherits methods from its parent, [DimensionRecordResult](https://github.com/GoMeddo/js-sdk/wiki/DimensionRecordResult).

### numberOfresources
Syntax
```javascript
numberOfresources()
```

**Return value**:
The number of resources in the result.

**Description**

Gets the number of resources in the result.

***

### getResourceIds
Syntax
```javascript
getResourceIds()
```

**Return value**:
A list of all the resource ids in the result.

**Description**

Gets a list of all the resource ids in the result.

***

### getResource
Syntax
```javascript
getResource(idOrName)
```
**Parameters**:
- `idOrName`
The id of name of the resource you want to receive

**Return value**:
The [Resource](https://github.com/GoMeddo/js-sdk/wiki/Resource) matching the id of name.