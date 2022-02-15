![Untitled](https://user-images.githubusercontent.com/89177551/154111473-db9a1574-597b-46c2-9223-22e0bde0f180.png)

DB diagram link: [here](https://dbdiagram.io/d/620af09985022f4ee5932ee1)


## `Users`

| column name        | data type | details               |
| ------------------ | --------- | --------------------- |
| id                 | integer   | not null, primary key |
| email              | string    | not null, unique      |
| username           | string    | not null, unique      |
| hashed_password    | string    | not null              |

## `Questions`

| column name        | data type | details               |
| ------------------ | --------- | --------------------- |
| id                 | integer   | not null, primary key |
| question           | string    | not null, unique      |
| detail             | string    |                       |
| userId             | integer   | not null              |
| categoryId         | integer   |                       |
* userId references `Users` Table 
* categoryId references `Categories` Table (bonus feature)

## `Answers`

| column name        | data type | details               |
| ------------------ | --------- | --------------------- |
| id                 | integer   | not null, primary key |
| answer             | string    | not null              |
| upvotes            | integer   |                       |
| downvotes          | integer   |                       |
| userId             | integer   | not null              |
| questionId         | integer   | not null              |
* userId references `Users` Table 
* questionId references `Questions` Table 

## `Comments`

| column name        | data type | details               |
| ------------------ | --------- | --------------------- |
| id                 | integer   | not null, primary key |
| comment            | string    | not null              |
| userId             | integer   | not null              |
| answerId           | integer   | not null              |
* userId references `Users` Table 
* answerId references `Answers` Table 

## `Categories` (Bonus Feature)

| column name        | data type | details               |
| ------------------ | --------- | --------------------- |
| id                 | integer   | not null, primary key |
| name               | string    | not null              |
| userId             | integer   | not null              |
* userId references `Users` Table 


