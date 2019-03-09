```js

{
  entities: {
      users: {
          id: 1,
          name: "Mak",
          email: "mak@appacademy.com",
      },

      foods: {
        1: {
          name: "apple",
          expirationDate: "2019-04-18"
        },
        2: {
          name: "milk",
          expirationDate: "2019-05-20"
        },
        3: {
          name: "carrots",
          expirationDate: "",
        },
      },

    userFoods: [1, 2, 3],

    recipes: {
      1: {
        title: "Apple Pie",
        imgUrl: "someimgurl.jpg",
        description: "Some description about this apple pie recipe",
      },
      2: {
        title: "Carrot Smoothie",
        imgUrl: "someotherimgurl.png",
        description: "Some description about this carrot smoothie recipe",     
      },
    },

    recipeSaves: {
      20: {
        id: 20,
        userId: 1,
        recipeUrl: "someurltoasavedrecipe.com",
        title: "Shashuka",
        imgUrl: "imgurltothiswonderfulrecipe.jpg",
      },

      25: {
        id: 25,
        userId: 1,
        recipeUrl: "chiaseedpudding.com",
        title: "Chia Seed Pudding",
        imgUrl: "ichia.jpg",      
      }
    },

    ui: {
      loading: true/false
    },

    errors: {
      login: ["Incorrect username/password combination"],
      signUp: ["Username already taken"]
    },

    session: { 
      currentUserId: 1 
    }
  }
}
```