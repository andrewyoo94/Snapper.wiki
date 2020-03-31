# Schema

### Users

| Column name     | Data type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| photos          | array     | not null              |
| likes           | array     | not null              |
| password_digest | string    | not null              |
| session_token   | string    | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at	  | datetime  | not null              |
* Users has many photos and likes

### Photos

| Column name     | Data type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| body            | string    | not null              |
| photographer_id | string    | not null, unique      |
| user_likes      | array     | not null              |
| created_at      | datetime  | not null              |
| updated_at	  | datetime  | not null              |

### Groups

| Column name     | Data type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| body            | string    | not null              |
| admin_id        | string    | not null, unique      |
| photos_id       | integer   | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at	  | datetime  | not null              |

### Likes 

| Column name     | Data type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| user_id         | integer   | not null, foreign key |
| photo_id        | integer   | not null, foreign key |
| created_at      | datetime  | not null              |
| updated_at	  | datetime  | not null              |

### Follows (follow user/group)

| Column name     | Data type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| user_id         | integer   | not null, foreign key |
| group_id        | integer   | not null, foreign key |
| created_at      | datetime  | not null              |
| updated_at	  | datetime  | not null              |