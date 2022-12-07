Object that allows for the combining of different conditions with OR. Implements [ConditionElement](https://github.com/booker25/js-sdk/wiki/ConditionElement).

## Example
```javascript
const singleCondition = new Condition('B25__Resource_Type__r.Name', Operator.EQUAL, 'Single Room')
const doubleCondition = new Condition('B25__Resource_Type__r.Name', Operator.EQUAL, 'Double Room')
const orCondition = new OrCondition([singleCondition, doubleCondition])
```

## Constructor
OrCondition(conditionElements)

**Parameters**
- `conditionElements` The condition elements to combine. Entries have to implement [ConditionElement](https://github.com/booker25/js-sdk/wiki/ConditionElement).