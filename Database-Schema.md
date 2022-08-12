# Database Schema

## `users`

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null, primary key
`first_name` | string | not null
`last_name` | string | not null
`email` | string | not null, indexed, unique
`phone_number` | integer| | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ has_many `:reviews`
+ has_many `:transactions`


## `restaurants`

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null, primary key
`name` | string | not null | not null, indexed, unique 
`address` | string | not null, indexed, unique
`description` | text | not null
`menu_id` | integer | not null, indexed, foreign key
`rating` | float | 
`pricing_rating` | integer | 
`hours` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ index on `name, unique: true`
+ index on `address, unique: true`
+ index on `menu_id, unique: true`
+ has_one `:menu`
+ has_many `:menu_items`
+ has_many `:reviews`

## `menu`

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null, primary key
`restaurant_id` | integer | | not null, indexed, unique, foreign key
`restaurant_name` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ index on `restaurant_id, unique: true`
+ belongs_to `:restaurant`
+ has_many `:menu_item`

## `menu_items`

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null, primary key
`item_name` | string | not null
`item_price` | float | not null
`description` | text | 
`menu_id` | integer | | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ belongs_to `:menu`

## `transactions`

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null primary key
`user_id` | integer | not null, indexed, foreign key
`total` | float | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null


+ belongs_to `:user`
+ has_many `:transaction_items`

## `transaction_items`

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null, primary key
`menu_item_id` | integer | not null, indexed, foreign key
`transaction_id` | integer | not null, indexed, foreign key
`quantity` | integer | not null
`item_price` | float | not null
`total` | float | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null


+ belongs_to `:transaction`

## `reviews`

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------|
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`restaurant_id` | integer | not null, indexed, foreign key
`description` | text | not null
`rating` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ has_one `:user`
+ belongs_to `:user`
+ belongs_to `:restaurant`




