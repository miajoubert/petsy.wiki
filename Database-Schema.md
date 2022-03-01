![image](https://user-images.githubusercontent.com/90011085/156266684-48d61da7-9856-4d08-8fb4-50595278aece.png)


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
