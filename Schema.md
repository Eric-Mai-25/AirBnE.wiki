# Postgres Database Schema


### Users Table

| Column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed unique  |
| create_at       | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* has_many 
* has_many 

### Listings Table

| Column Name   | Data Type    | Description         |
|---------------|--------------|---------------------|
| listing_id    | Primary Key  | Unique listing identifier |
| host_id       | Foreign Key (Users) | User ID of the host |
| title         | String       | Listing title       |
| description   | Text         | Listing description |
| price_per_night | Decimal(10, 2) | Nightly rental price |
| location      | String       | Listing location    |
| property_type | String       | Type of property    |
| number_of_bedrooms | Integer | Number of bedrooms |
| number_of_bathrooms | Integer | Number of bathrooms |
| maximum_guests | Integer    | Maximum guests allowed |
| availability_calendar | Text | Calendar of availability |

### Reservations Table

| Column Name   | Data Type    | Description         |
|---------------|--------------|---------------------|
| reservation_id | Primary Key | Unique reservation identifier |
| guest_id      | Foreign Key (Users) | User ID of the guest |
| listing_id    | Foreign Key (Listings) | Listing ID being reserved |
| check_in_date | Date         | Check-in date       |
| check_out_date | Date        | Check-out date      |
| total_price   | Decimal(10, 2) | Total reservation cost |
| reservation_status | String  | Status of the reservation |

### Reviews Table

| Column Name   | Data Type    | Description         |
|---------------|--------------|---------------------|
| review_id     | Primary Key  | Unique review identifier |
| user_id       | Foreign Key (Users) | User ID of the reviewer |
| listing_id    | Foreign Key (Listings) | Listing ID being reviewed |
| rating        | Integer      | User's rating       |
| comment       | Text         | Review comment      |
| review_date   | Date         | Date of the review  |

### Payments Table

| Column Name   | Data Type    | Description         |
|---------------|--------------|---------------------|
| payment_id    | Primary Key  | Unique payment identifier |
| user_id       | Foreign Key (Users) | User ID of the payer |
| reservation_id | Foreign Key (Reservations) | Reservation ID associated with the payment |
| payment_date  | Date         | Date of the payment  |
| payment_amount | Decimal(10, 2) | Payment amount   |
| payment_status | String      | Payment status      |

