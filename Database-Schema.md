## Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| fullName       | varchar   | not null              |
| hashedPassword | varchar   | not null              |
| emailAddress   | varchar   | not null, unique      |
| isExpert       | boolean   | not null              |
| biography      | text      | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |

## Classes
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| userId       | integer   | not null, foreign key |
| title        | varchar   | not null              |
| body         | text      | not null              |
| requiredTime | integer   | not null              |
| availableTime| integer   | not null              |
| price        | integer   | not null              |
| videoLink    | string    | not null              |
| createdAt    | timestamp | not null              |
| updatedAt    | timestamp | not null              |
* userId references Users table pk

## boughtClasses
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| expertId    | integer   | not null, foreign key |
| classId     | integer   | not null, foreign key |
| createdAt   | timestamp | not null              |
* userId references Users table pk
* expertId references Users table pk
* classId references Classes table pk

## Reviews

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| reviewerId  | integer   | not null, foreign key |
| reviewedId  | integer   | not null, foreign Key |
| title       | text      | not null              |
| body        | text      | not null              |
| classId     | integer   | not null, foreign Key |
| createdAt   | timestamp | not null              |
* reviewerId references Users table pk
* reviewedId references Users table pk
* classId references Classes table pk