# Schema

### Users

| Column name     | Data type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| password_digest | string    | not null              |
| session_token   | string    | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at	  | datetime  | not null              |
* A user has many photos and comments

### Photos

| Column name     | Data type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| title           | string    | not null              |
| description     | string    | not null              |
| photographer_id | integer   | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at	  | datetime  | not null              |
* photographer_id references users
* A photo has many tags, comments

### Tags

| Column name     | Data type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| name            | string    | not null              |
| photo_id        | integer   | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at	  | datetime  | not null              |
* photo_id references photos

### Comments

| Column name     | Data type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| body            | string    | not null              |
| user_id         | integer   | not null              |
| photo_id        | integer   | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at	  | datetime  | not null              |
* user_id references users
* photo_id references photos


