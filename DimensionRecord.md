Dimension record object representing a dimension record in the salesforce org. Including time-slots on when the resource is available. The [AvailabilityTimeSlot](https://github.com/GoMeddo/js-sdk/wiki/AvailabilityTimeSlot) data will only be available if they were requested with the [DimensionRecordRequest](https://github.com/GoMeddo/js-sdk/wiki/DimensionRecordRequest).
## Instance properties
Inherits properties from its parent, [SObject](https://github.com/GoMeddo/js-sdk/wiki/SObject).
- **name** The name of the dimension record

## Instance methods
Inherits methods from its parent, [SObject](https://github.com/GoMeddo/js-sdk/wiki/SObject).
### getTimeSlots
Syntax
```javascript
getTimeSlots()
```

**Return value**:
The [AvailabilityTimeSlot](https://github.com/GoMeddo/js-sdk/wiki/AvailabilityTimeSlot) for this dimension record.

**Description**
Gets raw the time-slots for this dimension record. Only available if withAvailableSlotsBetween was called.

***

### getTimeSlots
Syntax
```javascript
getTimeSlots()
```

**Return value**:
The [AvailabilityTimeSlot](https://github.com/GoMeddo/js-sdk/wiki/AvailabilityTimeSlot) for this dimension record.

**Description**
Gets raw the time-slots for this dimension record. Only available if withAvailableSlotsBetween was called.