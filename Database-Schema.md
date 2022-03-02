![image](https://user-images.githubusercontent.com/90011085/156272684-77ab55f2-577b-4b45-add7-de31b436a73e.png)



# DB Schema

## Users

| Column Name     | Data Type | Details                         |
| --------------- | --------- | ------------------------------- |        
| id              | integer   | not null, pk                    |
| name            | string    | maxLength: 30, not null, unique |
| email           | string    | maxLength: 30, not null, unique |
| hashed_password | string    | maxLength: 30, not null         |
| created_at      | timestamp | not null                        |
| updated_at      | timestamp | not null                        | 

## Products

| Column Name | Data Type | Details      |
| ----------- | --------- | ------------ |        
| id          | integer   | not null, pk |
| seller_id   | integer   | not null, fk |
| name        | string    | not null     |
| image_url   | text      | not null     |
| description | text      | not null     |
| price       | float     | not null     |
| category_id | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `seller_id` references `user.id`
* `category_id` references `category.id`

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

* `buyer_id` references `user.id`
* `product_id` references `product.id`

## Categories

| Column Name | Data Type | Details      |
| ----------- | --------- | ------------ |        
| id          | integer   | not null, pk |
| name        | string    | not null     |

## Orders

| Column Name | Data Type | Details      |
| ----------- | --------- | ------------ |        
| id          | integer   | not null, pk |
| buyer_id    | integer   | not null, fk |
| product_id  | integer   | not null, fk |
| quantity    | integer   | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `buyer_id` references `user.id`
* `product_id` references `product.id`

## Shopping Cart

| Column Name | Data Type | Details      |
| ----------- | --------- | ------------ |        
| id          | integer   | not null, pk |
| buyer_id    | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `buyer_id` references `user.id`

## Association Table

| Column Name      | Data Type | Details      |
| ---------------- | --------- | ------------ |        
| product_id       | integer   | not null, fk |
| shopping_cart_id | integer   | not null, fk |

* `product_id` references `product.id`
* `shopping_cart_id` references `shopping_cart.id`