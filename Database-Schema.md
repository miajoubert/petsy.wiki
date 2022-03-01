![image](https://user-images.githubusercontent.com/90011085/156266684-48d61da7-9856-4d08-8fb4-50595278aece.png)


# DB Schema

table users {
  id integer pk
  name string
  email string
  hashed_password string
  created_at timestamp
}

table products {
  id integer pk
  seller_id integer
  name string
  image_url text
  description text
  price float
  category_id integer
  created_at timestamp
  updated_at timestamp
}

table reviews {
  id integer pk
  buyer_id integer
  product_id integer
  review text
  rating integer
  created_at timestamp
  updated_at timestamp
}

table categories {
  id integer pk
  name string
}

table orders {
  id integer pk
  buyer_id integer
  product_id integer
  quantity integer
  created_at timestamp
  updated_at timestamp
}