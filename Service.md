# Service
Wrapper for the Service SObject in salesforce. Includes [ServiceTimeSlot](https://github.com/booker25/js-sdk/wiki/ServiceTimeSlot) for when the services are available.
## Instance properties
Inherits properties from its parent, [SObject](https://github.com/booker25/js-sdk/wiki/SObject).
- **name**: The name of the service.
- **timeSlots**: A list of [ServiceTimeSlot](https://github.com/booker25/js-sdk/wiki/ServiceTimeSlot) for this service. Indicating when the service is available and when it is already booked. And the quantity still available for that service.

## Instance methods
Inherits methods from its parent, [SObject](https://github.com/booker25/js-sdk/wiki/SObject).