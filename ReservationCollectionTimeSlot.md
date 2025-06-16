Object containing the reservation collections related to the timeslot generation process plus the start and end date of the slot. ReservationCollectionTimeSlot serves primarily as a wrapper for the values returned from the `getBlueprintTimeslots` callout.

## Example
```javascript
const reservationCollectionTimeSlots = new ReservationCollectionTimeSlot(startDatetime, endDatetime, reservationCollections, firstCollection);
```

***

### getStartDateTime
```javascript
getStartDateTime()
```

**Return value**:
The start date set on the object.

***

### getEndDateTime
```javascript
getEndDateTime()
```

**Return value**:
The end date set on the object.

***

### getFirstCollection
```javascript
getFirstCollection()
```

**Return value**:
The first reservation collection on the object. Should match the first entry in `reservationCollections`

***

### getParentReservation
```javascript
getParentReservation()
```

**Return value**:
The parent reservation on the object, retrieved from the first collection.

***

### getReservationCollections
```javascript
getReservationCollections()
```

**Return value**:
The list of reservation collections on the object.