``` js

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "The_Real_Elon_Musk",
        email: "spacex123@gmail.com"
      },
      2: {
        id: 2,
        username: "Alessandro_Volta",
        email: "electro@gmail.com"
      }
    },
    comments: {
      1: {
        id: 1,
        body: "Really fast!",
        authorId: 17,
        productId: 2
      },
      2: {
        id: 2,
        body: "Great look!",
        authorId: 23,
        productId: 1
      }
    },
    products: {
      1: {
        id: 1,
        name: "Model Z",
        price: 120000,
        cartId: 24
      },
      2: {
        id: 2,
        name: "Model 7",
        price: 70000,
        cartId: 45
      }
    },
    carts: {
      1: {
        id: 1,
        ownerId: 16,
        itemCount: 2
      },
      2: {
        id: 2,
        ownerId: 34,
        itemCount: 4
      }
    } 
  },
  session: {
    currentUser: 1
  },
  ui: {
    modalOpen: true
  },
  errors: {
    userErrors: [],
    sessionErrors: [],
    postErrors: []
  }
}

```
