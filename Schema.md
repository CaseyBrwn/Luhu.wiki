# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


+ index on `:username, unique: true`
+ index on `:email, unique: true`
+ index on `:session_token, unique: true`
  
## `Shows`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `show_title`         | string    | not null                       |
| `genre`              | string    | not null                       |
| `description`        | string    | not null                       |
| `image_url`          | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `:id, unique: true`

## `Episodes`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `show_id`            | string    | not null                       |
| `episode_name`       | string    | not null                       |
| `description`        | string    | not null                       |
| `video_url`          | string    | not null                       |
| `image_url`          | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `show_id` references `show`
+  index on `:id, unique: true`

## `MyShows`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | string    | not null                       |
| `show_id`            | string    | not null                       |
| `user_id`            | string    | not null                       |

+ `show_id` references `show`
+ `user_id` references `show`
+ index on `[:user_id, show_id]`

  
## `Show comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `show_id`         | integer   | not null, indexed, foreign key |  
| `body`            | text      | not null                       |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `show_id` references `show`
+ index on `[:id], unique: true`
+ index on `[:user_id, :show_id]`

