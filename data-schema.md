# `Users`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
username       | string          | not null, unique, indexed
email          | string          | not null, unique, indexed
hashedPassword | binary string   | not null
createdAt      | date/time       | not null
updatedAt      | date/time       | not null
* Index on `username`
* Index on `email`

# `Bookings`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
placeId        | integer         | not null, foreign key
userId         | text            | not null, foreign key
startDate      | string          | not null
endDate        | string          | not null
createdAt      | date/time       | not null
updatedAt      | date/time       | not null

# `Places`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
content        | text            | not null
userId         | integer         | not null, foreign key
bookingId      | integer         | not null, indexed, foreign key
ratingId       | integer         | not null, foreign key
createdAt      | date/time       | not null
updatedAt      | date/time       | not null

# `Ratings`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
userId         | integer         | not null, indexed, foreign key
placeId        | integer         | not null, indexed, foreign key
createdAt      | date/time       | not null
updatedAt      | date/time       | not null
* `userId` references `Users` table
* `gameId` references `Games` table
* Unique Index on `[userId, gameId]`