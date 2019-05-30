# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |     
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `:username, unique: true`
+ index on `:session_token, unique: true`

  
## `Shows`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `:id, unique: true`

## `Episodes`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `show_id`            | integer   | not null                       |
| `title`              | string    | not null                       |
| `description`        | string    | not null                       |
| `episode_number`     | interger  | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `show_id` references `show`
+  index on `[:id, show_id]`

## `Movies`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+  index on `:id`

## `user_Shows`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | string    | not null                       |
| `videoable_id`       | integer   | not null                       |
| `videoable_type`     | string    | not null                       |
| `user_id`            | integer   | not null                       |

+ `videoable_id` references `show and movie`
+ `user_id` references `user`
+  index on `[:user_id, videoable_id]`


## `genres_joins_table`
| column name          | data type | details   | 
|:---------------------|:---------:|:----------| 
| `genere_id`          | integer   | not null  | 
| `genre`              | string    | not null  |  
| `videoable`          | integer   | not null, | 
| `videoable_type`     | string    | not null, |  

+ `videoable_id` references `show and movie`
+ `genere_id` references `genere`
+  index on `[:genere_id, videoable_id]`

## `genres_joins_table`
| column name          | data type | details   | 
|:---------------------|:---------:|:----------| 
| `id`                 | integer   | not null  | 
| `genre`              | string    | not null  |  

+  index on `:genere_id`




 
