![Petsy](https://user-images.githubusercontent.com/92398763/158048346-28154381-e4a4-4438-87fd-049e638145a5.png)

## Users

| Column Name     | Data Type | Details                         |
| --------------- | --------- | ------------------------------- |        
| id              | integer   | not null, pk                    |
| name            | string    | maxLength: 30, not null         |
| email           | string    | maxLength: 30, not null, unique |
| hashed_password | string    | maxLength: 30, not null         |

## Products

| Column Name | Data Type | Details      |
| ----------- | --------- | ------------ |        
| id          | integer   | not null, pk |
| seller_id   | integer   | not null, fk |
| category_id | integer   | not null, fk |
| name        | string    | not null     |
| image_url   | text      | not null     |
| description | text      | not null     |
| price       | float     | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `seller_id` references `users` table
* `category_id` references `categories` table

## Reviews

| Column Name | Data Type | Details      |
| ----------- | --------- | ------------ |        
| id          | integer   | not null, pk |
| buyer_id    | integer   | not null, fk |
| product_id  | integer   | not null, fk |
| review      | text      | not null     |
| rating      | integer   | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `buyer_id` references `users` table
* `product_id` references `products` table

## Categories

| Column Name | Data Type | Details      |
| ----------- | --------- | ------------ |        
| id          | integer   | not null, pk |
| name        | string    | not null     |

## Orders

| Column Name  | Data Type | Details      |
| ------------ | --------- | ------------ |        
| id           | integer   | not null, pk |
| order_number | bigint    | not null     |
| buyer_id     | integer   | not null, fk |
| product_id   | integer   | not null, fk |
| quantity     | integer   | not null     |
| created_at   | timestamp | not null     |
| updated_at   | timestamp | not null     |

* `buyer_id` references `users` table
* `product_id` references `products` table