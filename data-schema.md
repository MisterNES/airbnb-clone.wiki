# `Users`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
username       | string          | not null, unique
email          | string          | not null, unique
hashedPassword | binary string   | not null
createdAt      | date/time       | not null
updatedAt      | date/time       | not null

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
* userId references Users table
* placeId references Places table

# `Places`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
title          | string          | not null
imageUrl       | string          | not null, unique
city           | string          | not null
state          | string          | not null
description    | text            | not null
createdAt      | date/time       | not null
updatedAt      | date/time       | not null


# `Ratings`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
userId         | integer         | not null, foreign key
placeId        | integer         | not null, foreign key
rating         | number          | not null
comment        | text            |
createdAt      | date/time       | not null
updatedAt      | date/time       | not null
* userId references Users table
* placeId references Places table