Dimension record object representing a dimension record in the salesforce org. Including time-slots on when the resource is available. The [AvailabilityTimeSlot](https://github.com/GoMeddo/js-sdk/wiki/AvailabilityTimeSlot) data will only be available if they were requested with the [DimensionRecordRequest](https://github.com/GoMeddo/js-sdk/wiki/DimensionRecordRequest).
## Instance properties
Inherits properties from its parent, [SObject](https://github.com/GoMeddo/js-sdk/wiki/SObject).
- **name** The name of the dimension record

## Instance methods
Inherits methods from its parent, [SObject](https://github.com/GoMeddo/js-sdk/wiki/SObject).
### generateDimensionRecordTimeSlots
Syntax
```javascript
const config = new TimeSlotConfiguration();
generateDimensionRecordTimeSlots(config);
```
**Parameters**:
- `config`
The [TimeSlotConfiguration](https://github.com/GoMeddo/js-sdk/wiki/TimeSlotConfiguration) to use to generate the timeslots.

**Return value**:
The open [SimpleTimeSlot](https://github.com/GoMeddo/js-sdk/wiki/SimpleTimeSlot) for this dimension record and config.

**Description**
Use the data from getTimeSlots to generate simple open timeslots that are easier to use when making UI for users to pick a timeslot.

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