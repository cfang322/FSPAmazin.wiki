```js 
{
  entities: {
    users: {
      3: {
        id: 3,
        name: "user789",
        email: "anotheruser@example.com"
      },
      99: {
        id: 4,
        name: "user010",
        email: "user@example.com"
      }
    },
    reviews: {
      202: {
        id: 2,
        userId: 4,
        productId: 2,
        rating: 4,
        title: "Nice purchase!",
        content: "Satisfied with the product."
      }
    },
    products: {
      3: {
        id: 3,
        name: "Product X",
        price: 29.99,
        description: "Exciting new product"
      },
      4: {
        id: 4,
        name: "Product Y",
        price: 79.99,
        description: "Premium quality item"
      }
    },
    cart: {
      2: {
        id: 2,
        userId: 4,
      }
    },
    cartItems: {
      2: {
        id: 2,
        cartId: 2,
        productId: 3,
        quantity: 2,
        userId: 99
      }
    }
  },
  errors: {
    signupForm: ["Username/Email already taken"],
    loginForm: ["Invalid credentials"]
  },
  ui: {
    loading: false,
    modal: false
  },
  session: { currentUserId: 4 }
}
```