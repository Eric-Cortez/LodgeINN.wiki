# `users`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| username | varchar(30) | not null, indexed, unique, max 30 characters |
| email | varchar(256) | not null, indexed, unique, max 256 characters |
| hashedPassword | binary string | not null |
| createdAt | timestamp | not null, default value of now()|
| updatedAt | timestamp | not null, default value of now() |
* index on `email, unique:true`
* index on `username, unique:true`

# `spots`
| column name  | data type    | details               |
|--------------|--------------|-----------------------|
| id           | integer      | not null, primary key |
| userId       | integer      | not null, foreign key |
| address      | varchar(255) | not null              |
| city         | varchar(255) | not null              |
| state        | varchar(50)  | not null              |
| country      | varchar(50)  | not null              |
| title        | varchar(100) | not null              |
| description  | text         | not null              |
| price        | integer      | not null              |
| zipCode      | integer      | not null              |
| guests       | integer      | not null              |
| bedrooms     | integer      | not null              |
| bathrooms    | integer      | not null              |
| createdAt    | timestamp    | not null              |
| updatedAt    | timestamp    | not null              |
* `userId` references `users` table
* `amenitiesId` references `amenities` table

# `bookings`
| column_name | data_type | details               | 
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |  
| spotId      | integer   | not null, foreign key |   
| userId      | integer   | not null, foreign key |  
| startDate   | datetime  | not null              |  
| endDate     | datetime  | not null              |  
| createdAt   | timestamp | not null              | 
| updatedAt   | timestamp | not null              | 
* `spotId` references `spots` table
* `userId` references `users` table


# `images`
| column_name | data_type    | details               |  
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |  
| spotId      | integer      | not null, foreign key |  
| url         | varchar(255) | not null              | 
| createdAt   | timestamp    | not null              | 
| updatedAt   | timestamp    | not null              |
* `spotId` references `spots` table

# `amenities`
| column name        | data type  | details                |
|--------------------|------------|------------------------|
| id                 | integer    | not null, primary key  |
| spotId             | integer    | not null, foreign key  |
| kitchen            | boolean    | not null               |
| privateBeachAccess | boolean    | not null               |
| firePlace          | boolean    | not null               |
| parking            | boolean    | not null               |
| pool               | boolean    | not null               |
| hotTub             | boolean    | not null               |
| pets               | boolean    | not null               |
| createdAt          | timestamp  | not null               |
| updatedAt          | timestamp  | not null               |
* `spotId` references `spots` table


# `reviews`
| column name | data type  | details                |
|-------------|------------|------------------------|
| id          | integer    | not null, primary key  |
| userId      | integer    | not null, foreign key  |
| spotId      | integer    | not null, foreign key  |
| rating      | integer    |                        |
| review      | text       |                        |
| createdAt   | timestamp  | not null               |
| updatedAt   | timestamp  | not null               |
* `spotId` references `spots` table
* `userId` references `users` table
