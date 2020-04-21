# Database Schema
---
## **`users`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------| -----------------------   |
| id            | integer       | not null, primary key      |
| username      | string        | not null, indexed, unique  |
| email         | string        | not null, indexed, unique  |
| session_token | string        | not null, indexed, unique  |
| password_digest | string      | not null                   |
| reputation    | integer       | not null                   |
| bronze_points | integer       | not null                   |
| silver_points | integer       | not null                   |
| gold_points   | integer       | not null                   |
| location      | string        | not null                   |

* index on **`username, unique: true`**
* index on **`email, unique: true`**
* index on **`session_token, unique: true`**



