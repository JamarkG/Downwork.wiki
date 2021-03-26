## Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| fullName       | varchar   | not null              |
| username       | varchar   | not null, unique      |
| hashedPassword | varchar   | not null              |
| emailAddress   | varchar   | not null, unique      |
| isExpert       | boolean   | not null              |
| biography      | text      | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |

## Classes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| title       | varchar   | not null              |
| body        | text      | not null              |
| requiredTime| integer   | not null              |
| price       | integer   | not null              |
| videoLink   | string    | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |
* userId references Users table

## boughtClasses
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| expertId    | integer   | not null, foreign key |
| classId     | integer   | not null, foreign key |
| videoLink   | string    | not null, foreign key |
| createdAt   | timestamp | not null              |
* userId references Users table
* expertId references Users table
* classId references Classes table
* videoLink references Classes table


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
* reviewerId references Users table
* reviewedId references Users table
* classId references Classes table