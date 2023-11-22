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
    - test