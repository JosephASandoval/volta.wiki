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
        authorId: 17
      },
      2: {
        id: 2,
        body: "Great look!",
        authorId: 23
      }
    },
    products: {
      1: {
        id: 1,
        name: "Model Z",
        price: 120000,
        cart_id: 24
      },
      2: {
        id: 2,
        name: "Model 7",
        price: 70000,
        cart_id: 45
      }
    },
    carts: {
      1: {
        id: 1,
        owner_id: 16,
        item_count: 2
      },
      2: {
        id: 2,
        owner_id: 34,
        item_count: 4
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
