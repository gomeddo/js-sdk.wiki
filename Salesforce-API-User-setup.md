# Setting up an API user
For communication with the salesforce it is recommended to setup a dedicated user so they can be assigned only the permissions required for your connection. This adds another layer of protection.
Create an API Only user, which has the following:
1. GoMeddo license (only required on Production orgs, you can skip this step on Sandbox orgs)
2. API Enabled
3. API Only User (only available in Enterprise Edition)
4. Password Never Expires (Required because if the password expires the authentication granted to the SDK be revoked)
5. A custom permission set created for the SDK. Required permissions documented here

# Required permissions
Depending on what functions of the SDK you want to use different permissions are required. This is why the package does not include a permission set.

## Rest Api Class permissions

To make requests to the GoMeddo APIs access has to be granted to the correct apex classes.

### ResourceRequest
To retrieve resources through the [ResourceRequest](https://github.com/GoMeddo/js-sdk/wiki/ResourceRequest) object.
1. B25.Rest_DimensionRecordsSearch_V1 (Used for general retrieval)
2. B25.Rest_Availability_V1 (When using the [withavailableslotsbetween](https://github.com/GoMeddo/js-sdk/wiki/ResourceRequest#withavailableslotsbetween) functionality)
3. B25.Rest_ServiceAvailability_V1 (When using the [includeservices](https://github.com/GoMeddo/js-sdk/wiki/ResourceRequest#includeservices) functionality)
### Saving Reservations
To save a reservation through the [saveReservation](https://github.com/GoMeddo/js-sdk/wiki/GoMeddo#savereservation) method
1. B25LP.Rest_Reservations_V1
### Running the price calculation
Through the [calculateprice](https://github.com/GoMeddo/js-sdk/wiki/GoMeddo#calculateprice) method
1. B25.Rest_PriceCalculation_V1

## Object and field permissions
### ResourceRequest
To retrieve resources through the [ResourceRequest](https://github.com/GoMeddo/js-sdk/wiki/ResourceRequest) object.
1. Read permission on the B25__Resource__c SObject.
2. Read permission on the fields that you retrieve on the B25__Resource__c SObject the B25__Resource_Type__c and B25__Parent__c are always included.
3. When using the [withavailableslotsbetween](https://github.com/GoMeddo/js-sdk/wiki/ResourceRequest#withavailableslotsbetween) functionality more permissions are required.
    * Read permission on the B25__Availability__c SObject with all fields.
    * Read permission on any fields configured in the resource dimension for conflict checking.
4. When using the [includeservices](https://github.com/GoMeddo/js-sdk/wiki/ResourceRequest#includeservices) functionality
   * Read permission on the B25__Service_Availability__c SObject
   * Read permission on the B25__Start__c, B25__End__c, B25__Service__c, B25__Resource__c, B25__Quantity__c fields on B25__Service_Availability__c
   * Read permission on the B25__Service_Reservation__c SObject
   * Read permission on the B25__Quantity__c B25__Service__c fields on the B25__Service_Reservation__c SObject.

### Saving Reservations
To save a reservation through the [saveReservation](https://github.com/GoMeddo/js-sdk/wiki/GoMeddo#savereservation) method
1. Create permission on the B25__Reservation__c and the fields that you set on the reservation.
2. If adding a contact. Create permission on contact and the fields set on the contact.
3. If adding a lead. Create permission on lead and the fields set on the lead.
4. If connecting the contact through reservation contacts is enabled Create permission on B25__ReservationContact__c and the B25__Reservation_Lookup__c and B25__Contact_Lookup__c fields
5. If connecting the lead through reservation contacts is enabled Create permission on B25__ReservationContact__c and the B25__Reservation_Lookup__c and B25LP__Lead__c fields

### Running the price calculation
If you use a custom price calculation that uses fields and check their permission those permissions will be required.


