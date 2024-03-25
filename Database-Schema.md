![image](https://github.com/vmoss1/TechTrist/assets/142066227/ab0481fd-3300-43ec-b15f-687440747461)

## `users`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| username    | varchar   | not null, unique      |
| password    | varchar   | not null              |
| email       | varchar   | not null, unique      |
| firstName   | varchar   | not null              |
| lastName    | varchar   | not null              |
| profilePicture | string | not null              |

## `boards`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| title       | varchar   | not null              |
| userId      | integer   | not null, foreign key |
| creationDate| datetime  | not null              |

- `userId` references `users` table

## `pins`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| title       | varchar   | not null              |
| description | varchar   | not null              |
| imageUrl    | varchar   | not null              |
| category    | varchar   | not null              |
| creationDate| timestamp | not null              |

- `userId` references `users` table

## `boardPins` - Join table

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| boardId     | integer   | not null, foreign key |
| pinId       | integer   | not null, foreign key |

- `boardId` references `boards` table
- `pinId` references `pins` table

## `comments`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| pinId       | integer   | not null, foreign key |
| body        | varchar   | not null              |
| createdAt   | datetime  | not null              |

- `userId` references `users` table
- `pinId` references `pins` table

## `likes`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| pinId       | integer   | not null, foreign key |
| createdAt   | datetime  | not null              |

- `userId` references `users` table
- `pinId` references `pins` table