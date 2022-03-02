## Petsy Redux State

## Petsy Redux State

```javascript
{
   users: {
      1: {
         id: 1,
         name: "Demo",
         email: "demo@aa.io"
      },
   },
   session: {
      user: {
         id: 1,
         name: 'Demo'
      }
   },
   products: {
      1: {
         id: 1,
         name: "Dog leash",
         seller_id: 1,
         image_url: "",
         description: "",
         price: 5,
         category_id: 1,
      },
      2: {
         id: 2,
         name: "Cat scratch post",
         seller_id: 1,
         image_url: "",
         description: "",
         price: 10,
         category_id: 2,
      },
   },
   reviews: {
      1: {
         id: 1,
         buyer_id: 1,
         product_id: 1,
         review: "",
         rating: 4
      },
      2: {
         id: 2,
         buyer_id: 1,
         product_id: 2,
         review: "",
         rating: 5
      },
   },
   categories: {
      1: {
         id: 1,
         name: "Bowls & Feeders",
      },
      2: {
         id: 2,
         name: "Cat Food",
      },
      3: {
         id: 3,
         name: "Cat Litter",
      },
      4: {
         id: 4,
         name: "Cat Toys",
      },
      5: {
         id: 5,
         name: "Clothing & Accessories",
      },
      6: {
         id: 6,
         name: "Dog Food",
      },
      7: {
         id: 7,
         name: "Dog Toys",
      },
      8: {
         id: 8,
         name: "Grooming",
      },
   },
   shopping_cart: {
      1: {
         id: 1,
         buyer_id: 1
      },
   },
   cart_product: {
      1: {
         product_id: 1,
         shopping_cart_id: 1
      },
   },
   orders: {
      1: {
         id: 1,
         buyer_id: 1,
         product_id: 1,
         quantity: 1
      },
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```