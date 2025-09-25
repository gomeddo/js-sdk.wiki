Helper object containing information specific to the frontend builder context. Used to support blueprint-based timeslot generation, payment processing, and reservation cancellation.

## Example
```javascript
const frontendBuilderDetails = goMeddo.buildFrontendBuilderDetails()
```

***

### setFrontendBuilderDeveloperName
Syntax
```javascript
setFrontendBuilderDeveloperName(developerName)
```
**Parameters**:
- `developerName`
The developer name of the matching frontend builder configuration.

**Return value**:
The frontend builder details object containing the new frontend builder developer name.

***

### getFrontendBuilderDeveloperName
Syntax
```javascript
getFrontendBuilderDeveloperName()
```

**Return value**:
The frontend builder developer name.

***

### setBlueprintDeveloperName
Syntax
```javascript
setBlueprintDeveloperName(blueprintDeveloperName)
```
**Parameters**:
- `blueprintDeveloperName`
The developer name of the B25__Reservation_Blueprint__c record to attach to the frontend builder context.

**Return value**:
The frontend builder details object containing the new blueprint developer name.

***

### getBlueprintDeveloperName
Syntax
```javascript
getBlueprintDeveloperName()
```

**Return value**:
The blueprint developer name.

***

### setShopperLocale (optional)
Syntax
```javascript
setShopperLocale(shopperLocale)
```
**Parameters**:
- `shopperLocale`
The shopper locale to associate with payments related to the frontend builder context.

**Return value**:
The frontend builder details object containing the new shopper locale.

***

### getShopperLocale
Syntax
```javascript
getShopperLocale()
```

**Return value**:
The shopper locale string.

***

### setCountryCode (optional)
Syntax
```javascript
setCountryCode(countryCode)
```
**Parameters**:
- `countryCode`
The country code to associate with payments related to the frontend builder context.

**Return value**:
The frontend builder details object containing the new country code.

***

### getCountryCody
Syntax
```javascript
getCountryCody()
```

**Return value**:
The country code string.

***