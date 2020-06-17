```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "mikehan"
        email: "mikehan@gogglemail.com",
      },
      2: {
        id: 2,
        username: "dwighthoward"
        email: "dwighth@example.com",
      }
    },
    businesses: {
      1: {
        id: 1,
        user_id: 2
        name: "Best Bar",
        address: "523 abc st",
        city: "Scranton",
        state: "PA",
        zipcode: 18503,
        phoneNumber: "(510)123-8523",
        website: 'bestbar.io'
      },
      2: {
        id: 2,
        user_id: 1
        name: "Fusion Restaurant",
        address: "463 clement St",
        city: "Richmond",
        state:  "CA",
        zipcode: 18705,
        phoneNumber: "(570)270-3818",
        website: ""
      },
    },
    reviews: {
      1: {
        id: 1,
        user_id: 1,
        business_id: 1,
        body: "it's a good place."
        rating: 5
      },
      2: {
        id: 2,
        user_id: 2,
        business_id: 2,
        body: "I like it very much"
        rating: 4
      },
    }
  },
  ui: {
    loading: true/false
  }
  errors: {
     login: incorrect username or password,
     review: body can't be blank
  }
}

```