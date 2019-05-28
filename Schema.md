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
| `aws_attach`         | string    | not null                       |
| `image_url`          | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `show_id` references `show`
+  index on `:id, unique: true`

## `Movies`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `Title`              | string    | not null                       |
| `description`        | string    | not null                       |
| `aws_attach`         | string    | not null                       |
| `image_url`          | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

## `user_Shows`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | string    | not null                       |
| `genreable_id`       | integer   | not null                       |
| `genreable_type`     | string    | not null                       |
| `user_id`            | integer   | not null                       |

+ `generable_id` references `show and moive`
+ `user_id` references `user`
+  index on `[:user_id, show_id]`


## `genres`
| column name          | data type | details   | 
|:---------------------|:---------:|:----------| 
| `id`                 | integer   | not null  | 
| `genre`              | string    | not null  |  
| `genreable_id`       | integer   | not null, | 
| `genreable_type`     | string    | not null, |  

+ `generable_id` references `show and moive`

  
## `Show comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `genreable_id`    | integer   | not null,                      | 
| `genreable_type`  | string    | not null,                      |
| `body`            | text      | not null                       |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |


+ `generable_id` references `show and moive`
+ index on `[:id], unique: true`
+ index on `[:generable_id]`

