Object containing the results of a [BlueprintTimeslotsRequest](https://github.com/GoMeddo/js-sdk/wiki/BlueprintTimeslotsRequest) including a method to retrieve the timeslot records.

## Example
```javascript
const blueprintRequest = gm.buildBlueprintTimeSlotsRequest()
    .setBlueprintName('Parent Blueprint')
    .setDuration(60)
    .setInterval(60)
    .setTimeslotRange(new DateRange(new Date(), 7, 0))
    .setMDARange(new DateRange(new Date(), 7, 0))
    .setPrototype({ B25__Resource__c: 'YOUR_SALESFORCE_RESOURCE_ID' })
    .getResults()
```

***

### getBlueprintTimeslots
Syntax
```javascript
getBlueprintTimeslots()
```

**Return value**:
A list of the [ReservationCollectionTimeSlots](https://github.com/GoMeddo/js-sdk/wiki/ReservationCollectionTimeSlot) matching the id or name.

**Description**

Gets the timeslot records.