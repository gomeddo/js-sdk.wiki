# ResourceRequest

## Example
```javascript
const resourceResult = b25.buildResourceRequest()
   .includeAllResourcesAt('<sfId>', '<sfId>')
   .withType('<sfId>')
   .withAvailableSlotsBetween('<startdatetime:Date>', '<enddatetime:Date>')
   .getResults()
```

### includeAllResourcesAt
Syntax
```javascript
includeAllResourcesAt('<sfId1>')
includeAllResourcesAt('<sfId1>', '<sfId2>')
includeAllResourcesAt('<sfId1>', '<sfId2>', /* … ,*/ '<sfIdN>')
```
**Parameters**: `sfIdN`
The Ids of the resources you want to retrieve. Child resources will also be retrieved.

**Return value**:
The updated resource request.

**Description**

Filter for all resources passed through and all children of those resources.

### withType
Syntax
```javascript
withType('<sfId1>')
withType('<sfId1>', '<sfId2>')
withType('<sfId1>', '<sfId2>', /* … ,*/ '<sfIdN>')
```
**Parameters**: `sfIdN`
The Ids of the resource types you want to filter on.

**Return value**:
The updated resource request.

**Description**

Only return resources of the specified types

### withCondition
Syntax
```javascript
withCondition('<condition>')
withCondition('<condition>', '<condition>')
withCondition('<condition>', '<condition>', /* … ,*/ '<condition>')
```
**Parameters**: `<conditionN>`
The condition(s) you want to filter on.

**Return value**:
The updated resource request.

**Description**

Only return resources that match the conditions.
Multiple conditions will be combined using AND.