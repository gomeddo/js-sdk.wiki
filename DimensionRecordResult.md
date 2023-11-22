Object containing the results of a [DimensionRecordRequest](https://github.com/GoMeddo/js-sdk/wiki/DimensionRecordRequest) including methods to get the individual dimension records.

## Example
```javascript
const dimensionResult = gm.buildDimensionRecordRequest()
   .withAvailableSlotsBetween(startDatetime, endDatetime)
   .getResults()
```

***

### numberOfDimensionRecords
Syntax
```javascript
numberOfDimensionRecords()
```

**Return value**:
The number of dimension records in the result.

**Description**

Gets the number of dimension records in the result.

***

### getObjectIds
Syntax
```javascript
getObjectIds()
```

**Return value**:
A list of all the dimension record ids in the result.

**Description**

Gets a list of all the dimension record ids in the result.

***

### getDimensionRecord
Syntax
```javascript
getDimensionRecord(idOrName)
```
**Parameters**:
- `idOrName`
The id of name of the dimension record you want to receive

**Return value**:
The [DimensionRecord](https://github.com/GoMeddo/js-sdk/wiki/DimensionRecord) matching the id of name.