# Postgres Database Schema

### Users Table

| Column Name   | Data Type    | Nullable | Unique | Description         |
|---------------|--------------|----------|--------|---------------------|
| id       | Bigint  | No       | Yes    | Unique user identifier |
| username      | String       | No       | Yes    | User's username     |
| email         | String       | No       | Yes    | User's email address |
| password_digest | String       | No       | No     | Hashed password     |
| session_token   | String       | No       | Yes    | Session token |
| profile_picture | String     | Yes      | No     | User's profile picture URL |
| registration_date | Date      | No       | No     | Registration date   |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* has_many `reviews`
* has_many `listing`

### Home Table

| Column Name   | Data Type    | Nullable | Unique | Description         |
|---------------|--------------|----------|--------|---------------------|
| home_id    | Bigint  | No       | Yes    | Unique home identifier |
| host_id       | Bigint | No  | No     | User ID of the host |
| title         | String       | No       | No     | Listing title       |
| description   | Text         | Yes      | No     | Listing description |
| price_per_night | Decimal(10, 2) | No | No     | Nightly rental price |
| location      | String       | No       | No     | Listing location    |
| property_type | String       | No       | No     | Type of property    |
| number_of_bedrooms | Integer | No  | No     | Number of bedrooms |
| number_of_bathrooms | Integer | No  | No     | Number of bathrooms |
| maximum_guests | Integer    | No       | No     | Maximum guests allowed |
| availability_calendar | Text | Yes | No     | Calendar of availability |

* index on `title, unique: true`
* index on `host_id, unique: true`
* belongs_to `user`
* has_many `reservations`

### Reservations Table

| Column Name   | Data Type    | Nullable | Unique | Description         |
|---------------|--------------|----------|--------|---------------------|
| reservation_id | Bigint | No       | Yes    | Unique reservation identifier |
| guest_id      | Bigint | No  | No     | User ID of the guest |
| home_id    | Bigint | No | No     | Listing ID being reserved |
| check_in_date | Date         | No       | No     | Check-in date       |
| check_out_date | Date        | No       | No     | Check-out date      |
| total_price   | Decimal(10, 2) | No | No     | Total reservation cost |
| reservation_status | String  | No       | No     | Status of the reservation |

* index on home_id
* index on guest_id
* belongs_to `user`
* belongs_to `listing`

### Reviews Table

| Column Name   | Data Type    | Nullable | Unique | Description         |
|---------------|--------------|----------|--------|---------------------|
| review_id     | Bigint | No       | Yes    | Unique review identifier |
| user_id       | Bigint | No  | No     | User ID of the reviewer |
| home_id    | Bigint | No | No     | Listing ID being reviewed |
| rating        | Integer      | No       | No     | User's rating       |
| comment       | Text         | Yes      | No     | Review comment      |
| review_date   | Date         | No       | No     | Date of the review  |

* index on user_id
* index on home_id
* belongs_to `user`
* belongs_to `listing`

### Payments Table

| Column Name   | Data Type    | Nullable | Unique | Description         |
|---------------|--------------|----------|--------|---------------------|
| payment_id    | Bigint | No       | Yes    | Unique payment identifier |
| user_id       | Bigint) | No  | No     | User ID of the payer |
| reservation_id | Bigint | No | No | Reservation ID associated with the payment |
| payment_date  | Date         | No       | No     | Date of the payment  |
| payment_amount | Decimal(10, 2) | No | No     | Payment amount   |
| payment_status | String      | No       | No     | Payment status      |

* index on user_id
* index on reservation_id
* belongs_to `user`
* belongs_to `reservation`
