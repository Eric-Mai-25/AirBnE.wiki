# Frontend Routes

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
## Listing Details
```
/listings/:id - Displays detailed information about a specific listing.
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
## Payments
```
/payments - Displays payment history and transactions for the user.
/payments/:id - Displays details of a specific payment transaction.
```
## Error Handling
```
/error - Displays error messages and information about any encountered errors.
```
