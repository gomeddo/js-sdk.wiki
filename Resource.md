# Resource
Resource object representing a resource in the salesforce org. Including time-slots on when the resource is available and services and whether they are available or not. The [AvailabilityTimeSlot](https://github.com/booker25/js-sdk/wiki/AvailabilityTimeSlot) data and services will only be available if they were requested with the [ResourceRequest](https://github.com/booker25/js-sdk/wiki/ResourceRequest).
## Instance properties
Inherits properties from its parent, [SObject](https://github.com/booker25/js-sdk/wiki/SObject).
- **name** The name of the resource
- **parentId** The id of the parent resource
- **parent** The parent [Resource](https://github.com/booker25/js-sdk/wiki/Resource).
- **children** A list of child [Resource](https://github.com/booker25/js-sdk/wiki/Resource). 
- **services** A Map<string, [Service](https://github.com/booker25/js-sdk/wiki/Service)> services mapped by id.

## Instance methods
Inherits methods from its parent, [SObject](https://github.com/booker25/js-sdk/wiki/SObject).
### getTimeSlots
Syntax
```javascript
getTimeSlots()
```

**Return value**:
The [AvailabilityTimeSlot](https://github.com/booker25/js-sdk/wiki/AvailabilityTimeSlot) for this resource.

**Description**
Gets the time-slots for this resource. Only available if withAvailableSlotsBetween was called.

***

### getAvailableServices
Syntax
```javascript
getAvailableServices()
```

**Return value**:
The available [Services](https://github.com/booker25/js-sdk/wiki/Service) for this resource.

**Description**
Gets the available services for this resource. Only available if withAvailableSlotsBetween, and includeServices were called.

***

### getService
Syntax
```javascript
getService(idOrName)
```
**Parameters**:
- `idOrName` The name or id of the service

**Return value**:
The [Service](https://github.com/booker25/js-sdk/wiki/Service) or undefined if not found

**Description**
Get the service matching the given id or name.