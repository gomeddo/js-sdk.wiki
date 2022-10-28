An example on how to use a resource request to get available resources. Find a time-slot that is open. And then create a reservation in that time-slot. Adding a service and a Contact.
```javascript
import Booker25 from "@booker25/sdk";
import Contact from "@booker25/sdk/dist/cjs/s-objects/contact";
import Reservation from "@booker25/sdk/dist/cjs/s-objects/reservation";
import { AvailabilitySlotType } from "@booker25/sdk/dist/cjs/time-slots/availability-time-slot";

const b25 = new Booker25(apiKey)
const startOfRange = new Date(Date.UTC(2022, 0, 1, 0, 0, 0, 0))
const endOfRange = new Date(Date.UTC(2022, 0, 2, 0, 0, 0, 0))
const resourceResult = await b25.buildResourceRequest()
    .withAvailableSlotsBetween(startOfRange, endOfRange)
    .includeServices(true)
    .getResults()

// The following code makes some assumptions for simplicity
// 1. There is a resource that has an open timeslot
// 2. That resource has a service named laptop.
// 3. The laptop service has enough available quantity for the timeslot we are booking.
// The service quanity can be checked by checking the timeslots in laptopService.timeSlots
const reservation = new Reservation();
// All resources in the list will have at least one open slot
for (const resourceId of resourceResult.getResourceIds()) {
    const matchingResource = resourceResult.getResource(resourceId)
    const laptopService = matchingResource.getService('Laptop')
    for (const timeslot of matchingResource.getTimeSlots()) {
        if (timeslot.type == AvailabilitySlotType.OPEN) {
            // Timeslot that is open found.
            // For this we just take up the full timeslot in actual deployments
            // you probably want to see if the timeslot is long enough and then 
            // trim it to the specific duration you want to reserve.
            reservation.setStartDatetime(timeslot.startOfSlot)
            reservation.setEndDatetime(timeslot.endOfSlot)
            reservation.setResource(matchingResource)
            // Also reserve two laptops.
            reservation.addService(laptopService, 2)
            
        }
    }
}

// Add a contact to the reservation
const userFirstName = 'App'
const userLastName = 'Booker25'
const userEmail = 'example@example.com'
reservation.setContact(new Contact(userFirstName, userLastName, userEmail))

// Save the reservation, contact, and service reservation
b25.saveReservation(reservation)
```