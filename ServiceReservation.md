# ServiceReservation
Wrapper for the service reservation SObject in salesforce.
## Example
```javascript
const serviceReservation = new ServiceReservation(service, 5)
```
## Constructor
ServiceReservation(service, quantity)

**Parameters**
- `service` The [Service](https://github.com/booker25/js-sdk/wiki/Service) you want to reserve with this service reservation.
- `quantity` The amount of the service you want to reserve

## Instance properties
Inherits properties from its parent, [SObject](https://github.com/booker25/js-sdk/wiki/SObject).
- **quantity**: Integer representing the quantity to be reserved.
- **unitPrice**: Number representing the price of the service per quantity.

## Instance methods
Inherits methods from its parent, [SObject](https://github.com/booker25/js-sdk/wiki/SObject).