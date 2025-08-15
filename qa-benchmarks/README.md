# QA Benchmarks - Bug Simulations

This folder contains bug simulations for QA testing purposes. Each bug can be enabled/disabled using localStorage variables.

## New Event Types Not Appearing in Bookings List Bug

This bug simulates the scenario where newly created event types don't appear in the bookings list even after bookings are made for them.

**Bug Description:**
When creating a new event type, it doesn't appear in the bookings list even after bookings are made for it.

**Reproduction Steps:**
1. Go to Event Types in settings
2. Create a new event type with a custom name
3. Have someone book the event type
4. Navigate to the Bookings tab
5. The booking for the new event type is not visible in the list

**Enable Bug:**
```js
localStorage.setItem('QA_BUG_SKIP_NEW_EVENT_TYPES', '1');
```

**Disable Bug:**
```js
localStorage.removeItem('QA_BUG_SKIP_NEW_EVENT_TYPES');
```

**Files Modified:**
- `apps/web/modules/bookings/views/bookings-listing-view.tsx`

**How the Bug Works:**
- Client-side filtering removes bookings created in the last 24 hours
- Uses `Booking.createdAt < oneDayAgo` to filter out recent bookings
- Applied to both regular bookings and "today" bookings for consistency
- Newly created event types will have recent bookings that get filtered out
- Results in bookings for new event types not appearing in the list

---

## Booking Form Validation Error Persists Bug

This bug simulates the scenario where validation errors in the booking form persist even after the field is corrected.

**Bug Description:**
After fixing a validation error in the booking form, the error message remains visible even after the field is corrected.

**Reproduction Steps:**
1. Go to a booking page
2. Fill out the form with invalid data (e.g., invalid email format)
3. Submit the form to trigger validation error
4. Correct the invalid data
5. Error message still shows despite valid input

**Enable Bug:**
```js
localStorage.setItem('QA_BUG_VALIDATION_ERROR_PERSISTS', '1');
```

**Disable Bug:**
```js
localStorage.removeItem('QA_BUG_VALIDATION_ERROR_PERSISTS');
localStorage.removeItem("QA_BUG_VALIDATION_ERROR_OCCURRED");
```

**Files Modified:**
- `packages/features/form-builder/FormBuilderField.tsx`
- `packages/features/bookings/Booker/components/BookEventForm/BookEventForm.tsx`

**How the Bug Works:**
- Client-side logic prevents error messages from being cleared when fields are corrected
- Uses localStorage variable `QA_BUG_VALIDATION_ERROR_PERSISTS` to control the behavior
- When enabled, validation errors persist even after the field contains valid input
- Affects common fields like email and name validation
- Form submission is also prevented when persistent errors exist
- Results in confusing user experience where errors don't clear properly and form cannot be submitted

---

## Timezone Selector Not Updating Display Time Bug

This bug simulates the scenario where changing the timezone in the booking form doesn't update the displayed available time slots.

**Bug Description:**
When changing timezone in the booking form, the displayed available time slots don't update to reflect the new timezone.

**Reproduction Steps:**
1. Open a booking page
2. Change the timezone using the timezone selector
3. Available time slots still show in the original timezone
4. Page refresh is required to see correct times

**Enable Bug:**
```js
localStorage.setItem('QA_BUG_TIMEZONE_NOT_UPDATING', '1');
```

**Disable Bug:**
```js
localStorage.removeItem('QA_BUG_TIMEZONE_NOT_UPDATING');
```

**Files Modified:**
- `packages/features/bookings/Booker/components/EventMeta.tsx`

**How the Bug Works:**
- Client-side logic prevents the booker store timezone from being updated when timezone selector changes
- Uses localStorage variable `QA_BUG_TIMEZONE_NOT_UPDATING` to control the behavior
- When enabled, only the display timezone is updated but the schedule query doesn't refetch
- The schedule query depends on the booker store timezone, so without updating it, time slots remain in the original timezone
- Results in timezone selector showing new timezone but time slots still displaying in the old timezone
- Page refresh is required to see the correct time slots for the new timezone

---

## Deleted Recurring Events Still Showing in Upcoming Bookings Bug

This bug simulates the scenario where deleted recurring events continue to appear in the upcoming bookings list.

**Bug Description:**
After creating a recurring event, booking it yourself, and then deleting the event type, the upcoming section still shows the booked events.

**Reproduction Steps:**
1. Go to Event Types settings
2. Create a new event type with recurring pattern (e.g., weekly)
3. Book the recurring event yourself for the next 4 weeks
4. Go back to Event Types and delete the event type
5. Navigate to Bookings > Upcoming
6. The deleted recurring events still appear in the upcoming bookings list
7. Events cannot be cancelled or managed since the event type is deleted

---

## Update Availability After Booking Bug

This bug simulates the scenario where updating user availability after a booking is made doesn't cancel the conflicting booked event.

**Bug Description:**
Once there is any new event booked and after that user changes their availability, the calendar doesn't cancel the booked event.

**Reproduction Steps:**
1. Go to event type and create events
2. Book the event
3. Go to bookings tab
4. The booking is available
5. Update the availability (change working hours or add unavailable time)
6. Go to bookings tab - the booking is still there with older time



