![schema](https://i.imgur.com/BLGwH0O.png)

## Users 
| column name | data type | details |
| ----------- | --------- | ------- | 
| id          | integer   | not null, primary key | 
| username    | string    | not null | 
| email       | string    | not null, unique | 
| bio   | string    | not null | 
| hashedPassword | string | not null | 
| created_at  | timestamp | not null | 
| updated_at  | timestamp | not null | 

## Followers 
| Column name | data type | details  |
|  ----------| ----------|--------- |
| id         | integer   | not null, primary key | 
| user_id    | integer   | not null, Foreign Key |
| follower_id| integer   | not null, Foreign Key |
| created_at | timestamp | not null | 
| updated_at | timestamp | not null |

* `user_id` references `Users` table  
* `follower_id` references `Users` table

## Likes
 
| Column name | data type | details  |
|  ----------| ----------|--------- |
| id         | integer   | not null, primary key | 
| user_id    | integer   | not null, unique, Foreign Key |
| post_id    | integer   | not null, unique, Foreign Key |
| timestamp    | datetime  | not null | 
| created_at | timestamp | not null | 
| updated_at | timestamp | not null |
* `user_id` references `Users` table
* `post_id` references `Posts` table


## Comments
| column name | data type | details  |
|  -----------| ----------|--------- |
| id          | integer   | not null, primary key | 
| caption     | string    | not null | 
| user_id     | integer   | not null, unique, Foreign Key |
| post_id     | integer   | not null, unique, Foreign Key |
| timestamp    | datetime  | not null | 
| created_at  | timestamp | not null | 
| updated_at  | timestamp | not null |
* `user_id` references `Users` table
* `post_id` references `Posts` table

## Posts
| column name | data type | details | 
| ----------- | --------- | ------- | 
| id          | integer   | not null, primary key|
| caption     | string    | not null | 
| userId      | string    | not null, unique, Foreign Key | 
| pic_url     | string    | not null | 
| timestamp    | datetime  | not null | 
| created_at  | timestamp | not null | 
| updated_at  | timestamp | not null | 
* `user_id` references `Users` table