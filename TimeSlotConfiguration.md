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
    - `start` (optional) The Date the first slot should start at.
    - `end` (optional)
    