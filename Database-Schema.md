# `users`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| username | varchar(30) | not null, indexed, unique, max 30 characters |
| email | varchar(256) | not null, indexed, unique, max 256 characters |
| hashedPassword | varchar | not null |
| createdAt | timestamp | not null, default value of now()|
| updatedAt | timestamp | not null, default value of now() |
* index on `email, unique:true`
* index on `username, unique:true`

# `spots`

# `bookings`

# `images`


# `amenities`


# `reviews`


