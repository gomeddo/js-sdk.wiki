# Welcome to the Booker25 js SDK wiki!

The Booker25 js SDK is a javascript package meant to allow for easy communication with your Booker25 implementation on Salesforce.

To do this the SDK provides helper objects and methods that allow you to:
1. Find resource records matching certain conditions
2. Find resource records that are available in a time-range and the timeslots those resource are available for.
3. See what and when services are available for each resource.
4. Create a reservation with an attached lead/contact and service reservations.
5. Run the Booker25 price calculation you configured without inserting the reservation.

In this wiki you will find the technical documentation explaining the different objects and methods in the SDK.

## Installing the SDK

The SDK can be installed through your preferred javascript package manager from the npm registry.

The package includes typescript typings and docstrings.

[npm: @booker25/sdk](https://www.npmjs.com/package/@booker25/sdk) 


You can also use the module in a script tag using unpkg.
In this case you will be using the esm module instead of the comonjs module.
```html
<script type="module">
    import Booker25 from "https://unpkg.com/@booker25/sdk@0.0.4/dist/esm/index.js";
</script>
```

## Other Setup
- Before using the SDK make sure the Salesforce org you will be making requests to has the required Booker25 versions. See [Required package versions](https://github.com/booker25/js-sdk/wiki/Required-package-versions).
- Check the [Salesforce settings](https://github.com/booker25/js-sdk/wiki/Salesforce-Settings) page to see if any settings need to be enabled for your use case.
- Check the [Salesforce Permissions](https://github.com/booker25/js-sdk/wiki/Salesforce-API-User-setup) page to create a dedicated API user to connect the sdk to your salesforce org. With no more permissions than are required for your use case.