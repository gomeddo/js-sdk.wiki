# AvailabilityTimeSlot
Time-slot used to indicate if a [Resource](https://github.com/booker25/js-sdk/wiki/Resource) is open closed or is blocked by a reservation. Indicated by the type field set to the [AvailabilitySlotType](#AvailabilitySlotType) enum.
## Instance properties
Inherits properties from its parent, [TimeSlot](https://github.com/booker25/js-sdk/wiki/TimeSlot).
- **type** The type of timeslot [AvailabilitySlotType](#AvailabilitySlotType).
## Instance methods
Inherits methods from its parent, [TimeSlot](https://github.com/booker25/js-sdk/wiki/TimeSlot).

# AvailabilitySlotType

AvailabilitySlotType enum tells you if a slot it open closed or reserved.

**Values**
- OPEN
- CLOSED
- RESERVATION