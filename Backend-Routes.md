# Backend Routes


## Users Routes

```
* GET /api/users - Returns user information for displayed users and for the User Search feature.
* POST /api/users - Sign up a new user.
```
## Session Routes
```
* GET /api/session - Restores the user's session.
* POST /api/session - Logs in a user.
* DELETE /api/session - Logs out a user.
```
## Listings Routes
```
* GET /api/listings - Returns relevant listings (filtered by data/params).
* GET /api/listings/:id - Returns a specific listing.
* POST /api/listings - Creates a new listing.
* PATCH /api/listings/:id - Edits a listing.
* DELETE /api/listings/:id - Removes a listing.
```
## Reservations Routes
```
* GET /api/reservations - Returns relevant reservations (filtered by data/params).
* GET /api/reservations/:id - Returns a specific reservation.
* POST /api/reservations - Creates a new reservation.
* PATCH /api/reservations/:id - Edits a reservation.
* DELETE /api/reservations/:id - Removes a reservation.
```
## Reviews Routes
```
* GET /api/reviews - Returns relevant reviews (filtered by data/params).
* GET /api/reviews/:id - Returns a specific review.
* POST /api/reviews - Creates a new review.
* PATCH /api/reviews/:id - Edits a review.
* DELETE /api/reviews/:id - Removes a review.
```
## Payments Routes
```
* GET /api/payments - Returns relevant payment transactions (filtered by data/params).
* GET /api/payments/:id - Returns a specific payment transaction.
* POST /api/payments - Creates a new payment transaction.
* PATCH /api/payments/:id - Edits a payment transaction.
* DELETE /api/payments/:id - Removes a payment transaction.


```