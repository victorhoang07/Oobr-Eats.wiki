# Database Schema

## Users

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null | primary key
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


## Restaurants

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null | primary key
`name` | string | not null | not null, indexed, unique 
`address` | string | not null, indexed, unique
`description` | text | not null
`menu_id` | integer | not null, indexed, unique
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

## Menu

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null | primary key
`restaurant_id` | integer | | not null, indexed, unique
`restaurant_name` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ index on `restaurant_id, unique: true`
+ belongs_to `:restaurant`
+ has_many `:menu_item`

## Menu Items

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null | primary key
`item_name` | string | not null
`item_price` | float | not null
`description` | text | 
`menu_id` | integer | | not null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ belongs_to `:menu`

## Transactions

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null | primary key
`user_id` | integer | not null, indexed
`total` | float | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null


+ belongs_to `:user`
+ has_many `:transaction_items`

## Transaction Items

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null | primary key
`menu_item_id` | integer | not null, indexed
`transaction_id` | integer | not null, indexed
`quantity` | integer | not null
`item_price` | float | not null
`total` | float | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null


+ belongs_to `:transaction`

## Reviews

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null | primary key
`user_id` | integer | not null, indexed
`restaurant_id` | integer | not null
`description` | text | not null
`rating` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ has_one `:user`
+ belongs_to `:user`
+ belongs_to `:restaurant`




