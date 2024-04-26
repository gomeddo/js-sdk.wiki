TimeSlot used to list all the possible reservations for a specific timeslot.
## Instance properties
Inherits properties from its parent, [TimeSlot](https://github.com/GoMeddo/js-sdk/wiki/TimeSlot).
- `reservations` List of [Reservation](https://github.com/GoMeddo/js-sdk/wiki/Reservation) objects.
## Instance methods
Inherits methods from its parent, [TimeSlot](https://github.com/GoMeddo/js-sdk/wiki/TimeSlot).

### getReservations
Syntax
```javascript
getReservations()
```

**Return value**:
A list of [Reservation](https://github.com/GoMeddo/js-sdk/wiki/Reservation) objects.

**Description**

Gets a list of all the possible reservations for this timeslot.

___

### numberOfReservations
Syntax
```javascript
numberOfReservations()
```

**Return value**:
The number of [Reservation](https://github.com/GoMeddo/js-sdk/wiki/Reservation) objects for this timeslot.

**Description**

Gets the number of reservations available for this timeslot.