# Booker25

The main object of the booker25 SDK. This object is constructed to establish the connection with the salesforce org through the widget proxy.

## Example

```javascript
import Booker25 from "@booker25/sdk"

const b25 = new Booker25('<api key>')
const resourceResult = await b25.buildResourceRequest().getResults()
```

constructor(apiKey: string, environment?: Environment);

**Parameters**
- `apiKey` The api key generated from the booker25 widget general settings page.
- `environment` What environment to connect to. Default: Environment.PRODUCTION

| Method | Description |
| --- | --- |
| `calculatePrice(reservation)` | Calculates the pricing fields on a [Reservation](https://github.com/booker25/js-sdk/wiki/Reservation) object |
***

### buildResourceRequest
Syntax
```javascript
buildResourceRequest()
```

**Return value**:
A new [ResourceRequest](https://github.com/booker25/js-sdk/wiki/ResourceRequest) authenticated to the connection of the Booker25 object.

**Description**
Creates a new [ResourceRequest](https://github.com/booker25/js-sdk/wiki/ResourceRequest) authenticated to the connection of the Booker25 object.

***

### saveReservation
Syntax
```javascript
saveReservation(reservation)
```
**Parameters***
- `reservation` A [Reservation](https://github.com/booker25/js-sdk/wiki/Reservation) that should be created in the connected salesforce org.
**Return value**:
A new [Reservation](https://github.com/booker25/js-sdk/wiki/Reservation) object with the fields of the old reservation and any newly populated or changed fields from salesforce.

**Description**
Saves a reservation with any attached objects to the salesforce org. How and if the contact/lead will be saved and linked to the reservation is dependant on the settings in the salesforce org. The contact and lead will also be duplicate checked and if an existing lead/contact was found that will be linked instead.

***

### calculatePrice
Syntax
```javascript
calculatePrice(reservation)
```
**Parameters***
- `reservation` A [Reservation](https://github.com/booker25/js-sdk/wiki/Reservation) that will be sent to saleforce and have the price calculations ran on it.
**Return value**:
The same [Reservation](https://github.com/booker25/js-sdk/wiki/Reservation) with the fields that the price calculation calculates populated. 

**Description**
Runs the price calculation configured in salesforce for this reservation without inserting the reservation into the database. Meant to be used to display the price of the reservation to users before creating the reservation.

# Environment
## Example

```javascript
import Booker25 { Environment } from "@booker25/sdk"

const b25 = new Booker25('<api key>', Environment.ACCEPTANCE)
const resourceResult = await b25.buildResourceRequest().getResults()
```

**Description**

Environment enum allows you to connect to different environments on the widget.
Use the value corresponding to the widget page you created your api key from.
**Values**
- DEVELOP
- ACCEPTANCE
- STAGING
- PRODUCTION