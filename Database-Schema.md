![image](https://github.com/vmoss1/TechTrist/assets/142066227/70fb1df6-c7e3-4ecb-9348-c29912f14923)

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

## 'followers'

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| followerId  | integer   | not null, unique      |
| followingId | integer   | not null              |

- `followerId` references `users` table
- `followingId` references `users` table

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

## `favorites`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| pinId       | integer   | not null, foreign key |
| createdAt   | datetime  | not null              |

- `userId` references `users` table
- `pinId` references `pins` table