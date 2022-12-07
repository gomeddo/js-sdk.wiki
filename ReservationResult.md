> **Note**  
> Coming soon


Object containing the results of a [ReservationRequest](https://github.com/booker25/js-sdk/wiki/ReservationRequest) including methods to get the individual reservations.

## Example
```javascript
const matchingReservations = reservationResult.getReservations()
```

***

### numberOfReservations
Syntax
```javascript
numberOfReservations()
```

**Return value**:
The number of reservations in the result.

**Description**

Gets the number of reservations in the result.

***

### getReservationIds
Syntax
```javascript
getReservationIds()
```

**Return value**:
A list of all the reservation ids in the result.

**Description**

Gets a list of all the reservation ids in the result.

***

### getReservation
Syntax
```javascript
getReservation(idOrName)
```
**Parameters**:
- `idOrName`
The id of name of the reservation you want to receive

**Return value**:
The [Reservation](https://github.com/booker25/js-sdk/wiki/Reservation) matching the id of name.

***

### getReservations
Syntax
```javascript
getReservations()
```

**Return value**:
A list of all [Reservations](https://github.com/booker25/js-sdk/wiki/Reservation).