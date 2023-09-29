# Postgres Database Schema

### Users Table

| Column Name   | Data Type    | Nullable | Unique | Description         |
|---------------|--------------|----------|--------|---------------------|
| user_id       | Primary Key  | No       | Yes    | Unique user identifier |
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
| home_id    | Primary Key  | No       | Yes    | Unique home identifier |
| host_id       | Foreign Key (Users) | No  | No     | User ID of the host |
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
| reservation_id | Primary Key | No       | Yes    | Unique reservation identifier |
| guest_id      | Foreign Key (Users) | No  | No     | User ID of the guest |
| listing_id    | Foreign Key (Listings) | No | No     | Listing ID being reserved |
| check_in_date | Date         | No       | No     | Check-in date       |
| check_out_date | Date        | No       | No     | Check-out date      |
| total_price   | Decimal(10, 2) | No | No     | Total reservation cost |
| reservation_status | String  | No       | No     | Status of the reservation |

* belongs_to `user`
* belongs_to `listing`

### Reviews Table

| Column Name   | Data Type    | Nullable | Unique | Description         |
|---------------|--------------|----------|--------|---------------------|
| review_id     | Primary Key | No       | Yes    | Unique review identifier |
| user_id       | Foreign Key (Users) | No  | No     | User ID of the reviewer |
| listing_id    | Foreign Key (Listings) | No | No     | Listing ID being reviewed |
| rating        | Integer      | No       | No     | User's rating       |
| comment       | Text         | Yes      | No     | Review comment      |
| review_date   | Date         | No       | No     | Date of the review  |


* belongs_to `user`
* belongs_to 'listing`

### Payments Table

| Column Name   | Data Type    | Nullable | Unique | Description         |
|---------------|--------------|----------|--------|---------------------|
| payment_id    | Primary Key | No       | Yes    | Unique payment identifier |
| user_id       | Foreign Key (Users) | No  | No     | User ID of the payer |
| reservation_id | Foreign Key (Reservations) | No | No | Reservation ID associated with the payment |
| payment_date  | Date         | No       | No     | Date of the payment  |
| payment_amount | Decimal(10, 2) | No | No     | Payment amount   |
| payment_status | String      | No       | No     | Payment status      |

* belongs_to `user`
* belongs_to `reservation`
