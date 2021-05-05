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
    reviews: {
      1: {
        id: 1,
        content: "Really fast!",
        rating: 5,
        authorId: 17,
        productId: 2
      },
      2: {
        id: 2,
        content: "Great look!",
        rating: 4,
        authorId: 23,
        productId: 1
      }
    },
    products: {
      1: {
        id: 1,
        name: "Model 3",
        price: 36000,
        exterior: "white",
        interior: "black",
        wheelType: "Aero Wheels",
        view: "front=",
        selfDriving: false
      },
      2: {
        id: 2,
        name: "Model S",
        price: 78000,
        exterior: "red",
        interior: "cream",
        wheelType: "Arachnid Wheels",
        view: "rear",
        selfDriving: true
      }
    },
    cartItems: {
      1: {
        id: 1,
        userId: 16,
        productId: 2,
        quantity: 2
      },
      2: {
        id: 2,
        userId: 34,
        productId: 1,
        quantity: 3
      }
    }
  },
  session: {
    id: 1
  },
  errors: {
    sessionErrors: [],
    reviewErrors: []
  }
}

```
