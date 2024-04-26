Object containing the results of a [TimeSlotsRequest](https://github.com/GoMeddo/js-sdk/wiki/TimeSlotsRequest), including methods to get the all or individual timeslots.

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

## Instance methods

### getTimeSlots
Syntax
```javascript
getTimeSlots()
```

**Return value**:
A list of [ReservationTimeSlot](https://github.com/GoMeddo/js-sdk/wiki/ReservationTimeSlot) objects.

**Description**

Gets a list of all the timeslots in the result.

***

### numberOfTimeSlots
Syntax
```javascript
numberOfTimeSlots()
```

**Return value**:
The number of timeslots in the result.

**Description**

Gets the number of timeslots in the result.

***

### getUpcomingTimeSlot
Syntax
```javascript
getUpcomingTimeSlot(date)
```
**Parameters**:
- `date`
A javascript `date` object

**Return value**:
A single [ReservationTimeSlot](https://github.com/GoMeddo/js-sdk/wiki/ReservationTimeSlot) object or `null`

**Description**

Get the upcoming timeslot to a given time.

***

### getUpcomingTimeSlots
Syntax
```javascript
getUpcomingTimeSlots(date, count)
```
**Parameters**:
- `date`
A javascript `date` object
- `count`
The number of timeslots to return, if `undefined`, will return all from `date` onwards.

**Return value**:
A list of [ReservationTimeSlot](https://github.com/GoMeddo/js-sdk/wiki/ReservationTimeSlot) objects or an empty list.

**Description**

Get the upcoming timeslot to a given time.

***

### getTimeSlotAtTime
Syntax
```javascript
getTimeSlotAtTime(date)
```
**Parameters**:
- `date`
A javascript `date` object

**Return value**:
A single [ReservationTimeSlot](https://github.com/GoMeddo/js-sdk/wiki/ReservationTimeSlot) object or `null`

**Description**

Get a timeslot with a specific starting time.

***

### getTimeSlotsAtTime
Syntax
```javascript
getTimeSlotsAtTime(date)
```
**Parameters**:
- `date`
A javascript `date` object

**Return value**:
A list of [ReservationTimeSlot](https://github.com/GoMeddo/js-sdk/wiki/ReservationTimeSlot) objects or an empty list.

**Description**

Get timeslots with a specific starting time.

***

### getTimeSlotsBetween
Syntax
```javascript
getTimeSlotsBetween(startRange, endRange)
```
**Parameters**:
- `startRange`
A javascript `date` object
- `endRange`
A javascript `date` object

**Return value**:
A list of [ReservationTimeSlot](https://github.com/GoMeddo/js-sdk/wiki/ReservationTimeSlot) objects or an empty list.

**Description**

Get timeslots within a time range (from the existing results).