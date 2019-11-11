
# users

| `Column Name`   | `Data Type` | `Details`                    |
|-----------------|-------------|------------------------------|
| id              | integer     | not null, primary key        |
| email           | string      | not null indexed unique      |
| password digest | string      | not null                     |
| session token   | string      | not null indexed unique      |
| store credit    | integer     | not null                     |
| created at      | datetime    | not null                     |
| updated at      | datetime    | not null                     |

* index on email uniqueness: true
* index on session token uniqueness: true
* index on password digest uniqueness: true

# carts

| `column name` | `data type` |  `details`               |
|-------------|-----------|------------------------------|
| id          | integer   | not null primary key         |
| user id     | integer   | not null foreign key indexed |
| items id | integer | not null |
| created at  | datetime  | not null                     |
| updated at  | datetime  | not null                     |


* index on user id

# cards

| `column name` | `data type` | `details`            |
|---------------|-------------|----------------------|
| id            | integer     | not null primary key |
| name          | string      | not null             |
| set id        | integer     | not null foreign key |
| rarity        | string      | not null             |
| set number    | integer     | not null             |
| description   | text        | not null             |
| created at | timestamp | not null |
|updated at | timestamp | not null |


# sellers

| `Column name`     | `data type` | `details`                 |
|-----------------|-----------|-------------------------|
| id              | integer   | not null primary key    |
| store name      | string    | not null indexed unique |
| email           | string    | not null indexed unique |
| password digest | string    | not null         |
| session token   | string    | not null indexed unique         |
| completed sales | integer   | not null                |
| created at      | timestamp | not null                |
| updated at      | timestamp | not null                |


* index on email uniqueness: true
* index on session token uniqueness: true


# listings

| `column name` | `data type` | `details`                            |
|---------------|-------------|--------------------------------------|
| id            | integer     | not null primary key                 |
| card id       | integer     | not null indexed foreign key indexed |
| price         | float       | not null indexed                     |
| foil          | boolean     | not null default false indexed       |
| condition     | string      | not null indexed                     |
| shipping cost | float       | not null indexed                     |
| language      | string      | not null indexed                     |
| seller id     | integer     | not null indexed                     |
| created at      | timestamp | not null                |
| updated at      | timestamp | not null                |


* index on most things as we want the ability to quickly grab and filter listings efficiently 
