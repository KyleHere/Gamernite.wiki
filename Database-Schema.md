![schema](https://i.imgur.com/U0WA022.png)

## Users
| column name | data type | details |
| ----------- | --------- | ------- | 
| id          | integer   | not null, primary key | 
| username    | string    | not null, unique | 
| email       | string    | not null, unique | 
| hashedPassword | string | not null | 


## Bookmarks
| column name | data type | details |
| ----------- | --------- | ------- | 
| id          | integer   | not null, primary key | 
| user_id     | integer    | not null |
| event_id    | integer    | not null | 
| created_at  | timestamp | not null | 
| updated_at  | timestamp | not null | 

* `user_id` references `Users` table
> one to many relationship [user can have many bookmarks but a bookmark can only be owned by one user]
* `event_id` references `Events` table
> one to many relationship [user can have many bookmarks but a bookmark can only be owned by one user]

## Events
| column name | data type | details |
| ----------- | --------- | ------- | 
| id          | integer   | not null, primary key | 
| name        | string    | not null |
| description    | string   | not null | 
| time  | datetime | not null | 
| price  | decimal | not null | 
| user_id  | integer | not null | 
| pic_url  | string | not null | 
| category_id  | integer | not null | 
| location  | string | not null | 
| created_at  | timestamp | not null | 
| updated_at  | timestamp | not null | 

* `user_id` references `Users` table
> one to many relationship [user can have many events but an event can only be owned by one user]
* `category_id` references `Categories` table
> many to many relationship [many categories can belong to many events]
## Tickets
| column name | data type | details |
| ----------- | --------- | ------- | 
| id          | integer   | not null, primary key | 
| event_id        | integer    | not null |
| user_id    | integer   | not null | 
| num_tickets  | datetime | not null | 
| created_at  | timestamp | not null | 
| updated_at  | timestamp | not null | 
* `event_id` references `Events` table
> one to many relationship [one event can sell many tickets]

## Categories
| id          | integer   | not null, primary key | 
| category        | string | not null |