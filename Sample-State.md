## State Shape Outline
+ `Entities`
  + `Businesses`
  + `Users`
  + `Reviews`
  + `Photos`
+ `UI`
+ `Session`
+ `Errors`


## Yelp Sample State

```js
{
  entities: {
    businesses: {
      1: {
        id: 1,
        name: "Boba Guys",
        image_url: "https://s3-media4.fl.yelpcdn.com/bphoto/bobaguys.jpg"
        address: "1002 16th St, San Francisco, CA 94107",
        cross_streets: "Connecticut St & Daggett St",
        neighborhood: "Potrero Hill"
        phone: "+14159672622",
        site_url: "bobaguys.com",
        price: "$",
        rating: 4.5,
        category: "boba tea"
        hours:{
          {
            "is_overnight": false,
            "end": "2200",
            "day": 0,
            "start": "1730"
          },
          {
            "is_overnight": false,
            "end": "2200",
            "day": 1,
            "start": "1730"
          },
          {
            "is_overnight": false,
            "end": "2200",
            "day": 2,
            "start": "1730"
          },
          {
            "is_overnight": false,
            "end": "2200",
            "day": 3,
            "start": "1730"
          },
          {
            "is_overnight": false,
            "end": "2200",
            "day": 4,
            "start": "1730"
          },
          {
            "is_overnight": false,
            "end": "2200",
            "day": 5,
            "start": "1730"
          },
          {
            "is_overnight": false,
            "end": "2200",
            "day": 6,
            "start": "1730"
          }
        }
      2: {
        id: 2,
        name: "Mr. and Mrs. Miscellaneous",
        image_url: "https://s3-media4.fl.yelpcdn.com/bphoto/mrmrs.jpg"
        address: "699 22nd St, San Francisco, CA 94107",
        phone: "+14159700750",
        price: "$", 
        rating: 4.5,
        category: "ice cream"
      },
    },
    reviews: {
      15: {
        id: 15,
        body: "Best ice cream in the city!",
        rating: 5,
        biz_id: 2,
        reviewer_name: 'Adrienne L.',
      }
      18: {
        id: 18,
        body: "I'm addicted to their strawberry matcha latte.",
        rating: 4,
        biz_id: 1,
        reviewer_name: 'Adrienne L.'  
      },
    }
    photos: {
      22: {
        id: 22,
        img_url: "https://s3-media1.fl.yelpcdn.com/bphoto/UEtTcuWl6mMKArY5fODiAA/o.jpg"
        img_caption: "A generous single scoop of Cooper Fox (single malt cherrywood whiskey) on a waffle cone."
        biz_id: 2,
        user_id: 1
      }
      25: {
        id: 25,
        img_url: "https://s3-media4.fl.yelpcdn.com/bphoto/FrcxSuTVhXQq8puPUkBx-Q/o.jpg"
        img_caption: "Strawberry Matcha Latte, Matchella, and Vanilla Rum & Matcha Custard Cakes"
        biz_id: 1,
        user_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  }
  session: {
    currentUser: null,
  }  
  errors: {
      session: ["Invalid credentials"]
  }
 
 [BONUS feature only] users: {
      7: {
        id: 7,
        name: "Adrienne L.",
        email: "adrienne@gmail.com",
        current_city: "San Francisco",
        img_url: "www.headshot.com"
      }
      8: {
        id: 8
        name: "Jerry L.",
        email: "jerry@gmail.com",
        current_city: "San Francisco",
      },
    }
}
```