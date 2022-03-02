![image](https://user-images.githubusercontent.com/90011085/156270142-cbd73a95-7a1c-435b-b6d1-8ff8146509b6.png)



# DB Schema

# Users

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| name | string | maxLength: 30, not null, unique |
| email | string | maxLength: 30, not null, unique |
| hashedPassword | string | maxLength: 30, not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null | 

## products

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| seller_id | integer | not null, fk |
| name | string | not null |
| image_url | text | not null |
| description | text | not null |
| price | float | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

# Reviews

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| buyer_id | integer | not null, fk |
| product_id | integer | not null, fk |
| review | text | not null |
| rating | integer | not null |
| createdAt| timestamp | not null |
| updatedAt | timestamp | not null |

# Categories

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| name | string | not null |

# Orders

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| buyer_id | integer | not null, fk |
| product_id | integer | not null, fk |
| quantity | integer| not null |
| createdAt| timestamp | not null |
| updatedAt | timestamp | not null |

# Shopping Cart

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| product_id | integer| not null, fk |
| createdAt| timestamp | not null |
| updatedAt | timestamp | not null |


# Relationships

Ref: "users"."id" < "products"."seller_id"

Ref: "users"."id" < "reviews"."buyer_id"

Ref: "products"."id" < "reviews"."product_id"

Ref: "categories"."id" < "products"."category_id"

Ref: "orders"."product_id" < "products"."id"

Ref: "orders"."buyer_id" < "users"."id"

Ref: "shopping_cart"."product_id" < "products"."id"

