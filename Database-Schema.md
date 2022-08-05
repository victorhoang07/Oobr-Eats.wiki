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


## Restaurants

| **column name** | **data type** | **details** 
| ----------- | ----------- | -----------
`id` | integer | not null | primary key
`name` | string | not null | not null, indexed, unique 
`address` | string | not null, indexed, unique
`description` | text | not null
`menu_id` | integer | not null, indexed, unique
`rating` | float | 
`pricing_rating` | string | 
`hours` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ index on `name, unique: true`
+ index on `address, unique: true`
+ index on `menu_id, unique: true`