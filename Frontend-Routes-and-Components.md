# Frontend Routes

* `/`
  * `Splash`
* `/login `
  * `SessionForm`
* `/signup `
  * `SessionForm`
* `/profile `
  * `Profile component`
* `/profile/edit`
  * `Profile Edit Form`
* `/homes/:id `
  * `Home show`
* `/homes/:id/reserve `
  * `Reservation Form`
* `/reservations`
  * `Reservation index`
* `/homes/:id/reviews`
  * `Review index`
* `/reviews/create`
* `/error`










## Home Page
```
/ - The default landing page, displaying a list of available listings and a search feature.
```
## User Authentication
```
/login - The login page for users.
/signup - The sign-up page for new users.
/logout - A route for logging out users.
```
## User Profile
```
/profile - The user's profile page, displaying their information and hosted listings.
/profile/edit - Allows users to edit their profile information.
```
## Homes Details
```
/homes/:id - Displays detailed information about a specific listing.
```
## Reservation
```
/listings/:id/reserve - Allows users to make a reservation for a specific listing.
/reservations - Displays a list of the user's reservations.
```
## Reviews
```
/listings/:id/reviews - Displays reviews for a specific listing.
/reviews/create - Allows users to create a review for a listing.
```
## Error Handling
```
/error - Displays error messages and information about any encountered errors.
```
