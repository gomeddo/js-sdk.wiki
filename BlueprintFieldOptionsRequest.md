Object used to retrieve configured possible options for a Field To Set on a blueprint. Taking into account the configuration of the field including the filter, but not conflict checks.

## Example
```javascript
const fieldOptionsRequest = gm.buildBlueprintFieldOptionsRequest('ReservationBlueprint', 'B25__Staff__c')
    .setFieldOnPrototype('B25__Resource__c', '<resourceId>')
    .includeAdditionalFields(new Set(['B25__Description__c', 'B25__Image_Url__c']))
    .getResults()
```

***

### setPrototype
Syntax
```javascript
setPrototype(prototype)
```
**Parameters**:
- `prototype`
The reservation to use to determine what fields are possible. B25__Resource__c is required if the field uses child of parent or available at parent.

**Return value**:
The updated blueprint field options request.

**Description**

Sets the reservation to use to determine what fields are possible. B25__Resource__c is required if the field uses child of parent or available at parent.

***

### setFieldOnPrototype
Syntax
```javascript
setFieldOnPrototype(fieldName, fieldValue)
```
**Parameters**:
- `fieldName`
The name of the field to set on the prototype
- `fieldValue`
The value to set on the prototype

**Return value**:
The updated blueprint field options request.

**Description**

Sets a field on the prototype reservation. Does not require a prototype to be set first. Setting a prototype directly will override these set fields.

***

### includeAdditionalField
Syntax
```javascript
includeAdditionalField(fieldname)
```
**Parameters**:
- `fieldname`
The fieldname of a field in salesforce on the sObject type of the field you are making a request for. That you want to be returned from the request.

**Return value**:
The updated blueprint field options record request.

**Description**

Add this field to the list of fields requested from the salesforce endpoint.

***

### includeAdditionalFields
Syntax
```javascript
includeAdditionalFields(fieldnameList)
```
**Parameters**:
- `fieldnameList`
The fieldnames of a field in salesforce on the sObject type of the field you are making a request for. That you want to be returned from the request.

**Return value**:
The updated blueprint field options record request.

**Description**

Add these fields to the list of fields requested from the salesforce endpoint.

***

### getResults
Syntax
```javascript
await getResults()
```

**Return value**:
A [BlueprintFieldOptionsResult](https://github.com/GoMeddo/js-sdk/wiki/BlueprintFieldOptionsResult) object with the records matching the request.

**Description**

`async` Calls the GoMeddo APIs to construct the requested blueprint field options records.