## Database Schema

### `businesses`

| column name  | data type| details                   |
| ------------ |:--------:| --------------------------|
| `id`         | integer  | not null, primary key
| `name`       | string   | not null, indexed 
| `address`    | string   | not null                  
| `phone`      | string   |
| `site_url`   | string   |
| `hours`      | string   |
| `cost`       | string   | not null |
| `type`       | string   | preset types - bakery, ice cream, bubble tea
| `created_at` | datetime |
| `updated_at` | datetime |

### `users`

| column name   | data type| details                   |
| ------------- |:--------:| --------------------------|
| `id`          | integer  | not null, primary key
| `name`        | string   | not null, indexed
| `email`       | string   | not null, indexed, unique 
| `current_city`| string   | not null                  
| `img_url`     | string   |
| `password_digest` | string   | not null
| `session_token`| string  | not null, unique
| `created_at`  | datetime |
| `updated_at`  | datetime |

### `reviews`

| column name   | data type| details                   |
| ------------- |:--------:| --------------------------|
| `id`          | integer  | not null, primary key
| `body`        | text     | not null                
| `rating`      | integer  | not null
| `biz_id`      | integer  | not_null, indexed, foreign key
| `user_id`     | integer  | not_null, indexed, foreign key
| `created_at`  | datetime |
| `updated_at`  | datetime |

### `photos`

| column name   | data type| details                   |
| ------------- |:--------:| --------------------------|
| `id`          | integer  | not null, primary key
| `img_url`     | string   | not null
| `img_caption` | string   |                
| `biz_id`      | integer  | not_null, indexed, foreign key
| `user_id`     | integer  | not_null, indexed, foreign key
| `created_at`  | datetime |
| `updated_at`  | datetime |



