``` js

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "The_Real_Elon_Musk",
        email: "spacex123@gmail.com",
        firstName: "Elon",
        lastName: "Musk"
      },
      2: {
        id: 2,
        username: "Alessandro_Volta",
        email: "electro@gmail.com",
        firstName: "Alessandro",
        lastName: "Volta"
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
        name: "Model 3",
        price: 36000,
        exteriorColor: "white",
        interiorColor: "black",
        wheelType: "Aero Wheels",
        trim: "Standard",
        selfDriving: false
      },
      2: {
        id: 2,
        name: "Model S",
        price: 78000,
        exteriorColor: "red",
        interiorColor: "cream",
        wheelType: "Arachnid Wheels",
        trim: "Premium",
        selfDriving: true
      }
    },
    cartItems: {
      1: {
        id: 1,
        ownerId: 16,
        productId: 2,
        itemCount: 2
      },
      2: {
        id: 2,
        ownerId: 34,
        productId: 1,
        itemCount: 3
      }
    },
    purchasedItems: {
      1: {
        id: 3,
        ownerId: 43,
        productId: 2
      },
      2: {
        id: 4,
        ownerId: 57,
        productId: 4
      }
    } 
  },
  session: {
    id: 1
  },
  ui: {
    modalOpen: true
  },
  errors: {
    sessionErrors: []
  }
}

```
