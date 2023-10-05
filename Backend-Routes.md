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
## Homes Routes
```
* GET /api/home - Returns relevant listings (filtered by data/params).
* GET /api/homes/:id - Returns a specific listing.
* POST /api/homes - Creates a new listing.
* PATCH /api/homes/:id - Edits a listing.
* DELETE /api/homes/:id - Removes a listing.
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
