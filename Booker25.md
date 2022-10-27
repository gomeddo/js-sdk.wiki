# Booker25

The main object of the booker25 SDK. This object is constructed to establish the connection with the salesforce org through the widget proxy.

## Example

```javascript
import Booker25 from "@booker25/sdk"

const b25 = new Booker25('<api key>')
const resourceResult = await b25.buildResourceRequest().getResults()
```

constructor(apiKey: string, environment?: Environment);

**Parameters**
- `apiKey` The api key generated from the booker25 widget general settings page.
- `environment` What environment to connect to. Default: Environment.PRODUCTION

| Method | Description |
| --- | --- |
| `buildResourceRequest()` | Creates a new [ResourceRequest](https://github.com/booker25/js-sdk/wiki/ResourceRequest) |
| `saveReservation(reservation)` | Saves a [Reservation](https://github.com/booker25/js-sdk/wiki/Reservation) object to Salesforce |
| `calculatePrice(reservation)` | Calculates the pricing fields on a [Reservation](https://github.com/booker25/js-sdk/wiki/Reservation) object |


# Environment
## Example

```javascript
import Booker25 { Environment } from "@booker25/sdk"

const b25 = new Booker25('<api key>', Environment.ACCEPTANCE)
const resourceResult = await b25.buildResourceRequest().getResults()
```

**Description**

Environment enum allows you to connect to different environments on the widget.
Use the value corresponding to the widget page you created your api key from.
**Values**
- DEVELOP
- ACCEPTANCE
- STAGING
- PRODUCTION