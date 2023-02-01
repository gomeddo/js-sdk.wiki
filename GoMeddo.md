The main object of the GoMeddo SDK. This object is constructed to establish the connection with the Salesforce org through the widget proxy.

## Example

```javascript
import GoMeddo from "@gomeddo/sdk"

const b25 = new GoMeddo('<api key>')
const resourceResult = await b25.buildResourceRequest().getResults()
```

## Constructor
GoMeddo(apiKey, environment)

**Parameters**
- `apiKey` The api key generated from the GoMeddo widget general settings page.
- `environment` [Environment](#Environment) enum. What environment to connect too. Default: `Environment.PRODUCTION`

## Static properties
- **version** The version of the sdk
## Instance methods
### buildResourceRequest
Syntax
```javascript
buildResourceRequest()
```

**Return value**:
A new [ResourceRequest](https://github.com/GoMeddo/js-sdk/wiki/ResourceRequest) authenticated to the connection of the GoMeddo object.

**Description**
Creates a new [ResourceRequest](https://github.com/GoMeddo/js-sdk/wiki/ResourceRequest) authenticated to the connection of the GoMeddo object.

***

> Note: Coming soon
### buildReservationRequest
Syntax
```javascript
buildReservationRequest()
```

**Return value**:
A new [ReservationRequest](https://github.com/GoMeddo/js-sdk/wiki/ReservationRequest) authenticated to the connection of the GoMeddo object.

**Description**
Creates a new [ReservationRequest](https://github.com/GoMeddo/js-sdk/wiki/ReservationRequest) authenticated to the connection of the GoMeddo object.

***

### saveReservation
Syntax
```javascript
saveReservation(reservation)
```
**Parameters***
- `reservation` A [Reservation](https://github.com/GoMeddo/js-sdk/wiki/Reservation) that should be created in the connected salesforce org.
**Return value**:
A new [Reservation](https://github.com/GoMeddo/js-sdk/wiki/Reservation) object with the fields of the old reservation and any newly populated or changed fields from salesforce.

**Description**
Saves a reservation with any attached objects to the salesforce org. How and if the contact/lead will be saved and linked to the reservation is dependant on the settings in the salesforce org. The contact and lead will also be duplicate checked and if an existing lead/contact was found that will be linked instead.

***

> Note: Coming soon
### updateReservation
equivalent to updateReservations([reservation])

***

> Note: Coming soon
### updateReservations
Syntax
```javascript
updateReservations(reservationList)
```

**Description**
Updates a list of reservations including related sObjects. Will not create contacts or leads, only junction records and service reservations.

***

> Note: Coming soon
### deleteReservation
equivalent to deleteReservations([reservation])

***

> Note: Coming soon
### deleteReservations
Syntax
```javascript
deleteReservations(reservationList)
```

**Description**
Deletes a reservation including junction sObjects and service reservations.

***

### calculatePrice
Syntax
```javascript
calculatePrice(reservation)
```
**Parameters***
- `reservation` A [Reservation](https://github.com/GoMeddo/js-sdk/wiki/Reservation) that will be sent to saleforce and have the price calculations ran on it.
**Return value**:
The same [Reservation](https://github.com/GoMeddo/js-sdk/wiki/Reservation) with the fields that the price calculation calculates populated. 

**Description**
Runs the price calculation configured in salesforce for this reservation without inserting the reservation into the database. Meant to be used to display the price of the reservation to users before creating the reservation.

# Environment
## Example

```javascript
import GoMeddo { Environment } from "@gomeddo/sdk"

const b25 = new GoMeddo('<api key>', Environment.ACCEPTANCE)
const resourceResult = await b25.buildResourceRequest().getResults()
```

**Description**

Environment enum allows you to connect to different environments on the widget.
Use the value corresponding to the widget page you created your api key from.

**Values**
- ACCEPTANCE
- STAGING
- PRODUCTION