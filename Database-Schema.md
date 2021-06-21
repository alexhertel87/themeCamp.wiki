# **Database Schema**

![Database Schema Diagram](https://github.com/alexhertel87/themeCamp/blob/d9262b31c8fe35ac32f48b428663458ccd21af1e/themeCamp.png)

## `users`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| username       | string    | not null, unique          |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

## `reviews`
| column name   | data type   | details                       |
|---------------|-------------|-------------------------------|
| id            | integer     | not null, primary key         |
| userId        | integer     | not null, unique, foreign key |
| campId        | integer     | not null, unique, foreign key |
| reviewId      | integer     | not null                      |
| content       | text        | not null                      |
| createdAt     | timestamp   | not null                      |
| updatedAt     | timestamp   | not null                      |

* `userId` references `users` table
* `campId` references `camps` table

## `reservations`
| column name   | data type   | details                       |
|---------------|-------------|-------------------------------|
| id            | integer     | not null, primary key         |
| userId        | integer     | not null, unique, foreign key |
| campId        | integer     | not null, unique, foreign key |
| startDate     | dateTime    | not null                      |
| endDate       | dateTime    | not null                      |
| content       | text        | not null                      |
| createdAt     | timestamp   | not null                      |
| updatedAt     | timestamp   | not null                      |

* `campId` references `camps` table
* `userId` references `users` table

## `camps`
| column name   | data type   | details                       |
|---------------|-------------|-------------------------------|
| id            | integer     | not null, primary key         | 
| userId        | integer     | not null, unique, foreign key |
| address       | varchar(50) | not null                      |
| latitude      | decimal     | not null                      |
| longitude     | decimal     | not null                      |
| campName      | varchar(100)| not null, unique              |
| createdAt     | timestamp   | not null                      |
| updatedAt     | timestamp   | not null                      |

* `userId` references `users` table

## `images`
| column name   | data type   | details                       |
|---------------|-------------|-------------------------------|
| id            | integer     | not null, primary key         | 
| campId        | integer     | not null, unique, foreign key |
| url           | varchar(255)| not null                      |
| createdAt     | timestamp   | not null                      |
| updatedAt     | timestamp   | not null                      |

* `campId` references `camps` table

## `giftItems`
| column name   | data type   | details                       |
|---------------|-------------|-------------------------------|
| id            | integer     | not null, primary key         | 
| campId        | integer     | not null, unique, foreign key |
| music         | boolean     |                               |
| fireFeatures  | boolean     |                               |
| beverages     | boolean     |                               |
| food          | boolean     |                               |
| ice           | boolean     |                               |
| artCar        | boolean     |                               |
| createdAt     | timestamp   | not null                      |
| updatedAt     | timestamp   | not null                      |

* `campId` references `camps` table