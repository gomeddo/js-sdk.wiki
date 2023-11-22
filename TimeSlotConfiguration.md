Object for defining how timeslots should be generated.

## Example
```javascript
const config = new TimeSlotConfiguration({
    slotDuration: number
    slotBoundary: number
    slotSpacing: number
    start: Date
    end: Date
})
```

## Constructor
TimeSlotConfiguration(config)

**Parameters**
- `config` The configuration of this TimeSlotConfiguration.
    - `slotDuration` The duration of the slots in minutes.
    - `slotBoundary` (optional) The number of minutes that a slot boundary should fall on. (see full explanation below)
    - `slotSpacing` (optional) The number of minutes between the start times of slots. Defaults to `slotDuration`.
    - `start` (optional) Start date of the range you want slots for any slots before this will not be returned.
    - `end` (optional) End date of the range you want slots for any slots after this will not be returned.


`slotBoundary` determines the multiple of minutes that a slot needs to be past the hour to be allowed to start there.

Example: if you provide 15 for this parameter slots are only allowed to start on a full hour or 15,30,45 minutes past a full hour.

Example: if you provide 5 for this parameter slots are only allowed to start on a full hour or 5,10,15,20,25,30,35,40,45,50,55 minutes past a full hour.