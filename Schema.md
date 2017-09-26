## Database Schema

### `businesses`

| column name  | data type| details                   |
| ------------ |:--------:| --------------------------|
| `id`         | integer  | not null, primary key
| `name`       | string   | not null, indexed 
| `img_url`    | string   | 
| `address`    | string   | not null                  
| `cross_streets` | string   |
| `neighborhood`  | string |
| `phone`      | string   |
| `site_url`   | string   |
| `menu_url`   | string   |
| `category`   | string   | not null, indexed
| `rating`     | float    | not null, indexed
| `cost`       | string   | not null, indexed |
| `hours`      | string   | not null
| `health_score` | integer |
| `created_at` | datetime |
| `updated_at` | datetime |

### `users`

| column name   | data type| details                   |
| ------------- |:--------:| --------------------------|
| `id`          | integer  | not null, primary key
| `username`    | string   | not null, unique, indexed               
| `password_digest` | string   | not null
| `session_token`| string  | not null, unique, indexed
| `created_at`  | datetime |
| `updated_at`  | datetime |

### `reviews`

| column name   | data type| details                   |
| ------------- |:--------:| --------------------------|
| `id`          | integer  | not null, primary key
| `body`        | text     | not null                
| `rating`      | integer  | not null
| `biz_id`      | integer  | not_null, indexed, foreign key
| `reviewer_name`| string  | not_null
| `reviewer_img` | string  | 
| `review_photos`| text |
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



