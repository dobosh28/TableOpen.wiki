# Database Schema 

## `users`
| column name        | data type     | details    
| ------------------ | ------------- | --------
| `id`               | integer       | not null, primary key 
| `first_name`       | string        | not null 
| `last_name`        | string        | not null
| `email`            | string        | not null, indexed, unique
| `password_digest`  | string        | not null 
| `session_token`    | string        | not null, indexed, unique
| `created_at`       | datetime      | not null 
| `updated_at`       | datetime      | not null

* index on `email, unique: true`
* index on `session_token, unique: true`

## `reservations`
| column name        | data type     | details    
| ------------------ | ------------- | --------
| `id`               | integer       | not null, primary key
| `user_id`          | integer       | not null, indexed, foreign key
| `restaurant_id`    | integer       | not null, indexed, foreign key
| `first_name`       | string        | not null
| `last_name`        | string        | not null
| `phone_number`     | string        | not null
| `party_size`       | integer       | not null
| `date`             | date          | not null
| `time`             | time          | not null
| `special_request`  | text          | 
| `created_at`       | datetime      | not null 
| `updated_at`       | datetime      | not null

* `user_id` references `users`
* `restaurant_id` references `restaurants`

## `restaurants`
| column name          | data type     | details    
| -------------------- | ------------- | --------
| `id`                 | integer       | not null, primary key
| `name`               | string        | not null, indexed
| `cross_street`       | string        | not null
| `neighborhood`       | string        | not null
| `hours_of_operation` | string        | not null
| `cuisines`           | string        | not null
| `dining_style`       | string        | not null
| `dress_code`         | string        | not null
| `parking_details`    | string        | not null
| `payment_options`    | string        | not null
| `website`            | string        | not null
| `address`            | string        | not null, indexed, unique
| `phone_number`       | integer       | not null, indexed, unique
| `cost`               | string        | not null
| `description`        | text          | not null
| `created_at`         | datetime      | not null
| `updated_at`         | datetime      | not null

* index on `name`
* index on `address, unique: true`
* index on `phone_number, unique: true`

## `reviews`
| column name        | data type     | details    
| ------------------ | ------------- | --------
| `id`               | integer       | not null, primary key
| `user_id`          | integer       | not null, indexed, foreign key
| `restaurant_id`    | integer       | not null, indexed, foreign key
| `rating_food`      | integer       | not null
| `rating_service`   | integer       | not null
| `rating_ambiance`  | integer       | not null
| `rating_value`     | integer       | not null
| `noise_level`      | integer       | not null
| `rating_overall`   | integer       | not null
| `body`             | text          | not null
| `created_at`       | datetime      | not null
| `updated_at`       | datetime      | not null

* `user_id` references `users`
* `restaurant_id` references `restaurants`

## `favorites`
| column name        | data type     | details    
| ------------------ | ------------- | --------
| `id`               | integer       | not null, primary key
| `user_id`          | integer       | not null, indexed, foreign key
| `restaurant_id`    | integer       | not null, indexed, foreign key
| `created_at`       | datetime      | not null
| `updated_at`       | datetime      | not null

* `user_id` references `users`
* `restaurant_id` references `restaurants`




