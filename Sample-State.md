``` 
entities: {
    users: {
      11: {
        id: 11,
        username: "Sparkle Pony",
        email: "sparklepony@burnermail.com"
      },
      25: {
        id: 25,
        username: "blue_tucan",
        email: "pikapika@burnermail.com",
      }
    },
    photos: {
      1: {
        id: 1,
        title: "Deep Playa",
        description: null
        userId: 11,
        comments: [2, 6, 22],
        tags: ["2012", "bike"],
      },
      2: {
        id: 2,
        title: "Sunrise at RobotHeart",
        description: "catching Lee Burridge's sunrise set"
        userId: 25,
        comments: [13, 16],
        tags: ["sunrise", "Robot Heart", "2018"],
      },
      3: {
        id: 3,
        title: "Fear Beast"
        description: "My favorite art piece of BM 2022",
        userId: 11,
        comments: null,
        tags: null,
      }
    },
    albums: {
      1: {
        id: 1,
        title: "BM 2019",
        description: null
        userId: 3,
      },
      2: {
        id: 2,
        title: "BM Art 2013",
        description: "Best art installations I saw in 2013"
        userId: 10,
      },
      3: {
        id: 3,
        title: "BM Fits"
        description: "Awesome outfits spotted at Burning Man",
        userId: 7,
      }
    },
    comments: {
      1: {
        id: 1,
        comment: "I was there too!",
        photoId: 17
        userId: 3,
      },
      2: {
        id: 2,
        comment: "This was my favorite year",
        photoId: 2,
        userId: 10,
      },
      3: {
        id: 3,
        comment: "Where was this?"
        photoId: 11,
        userId: 7,
      }
    },
    albumPhotos {
      7: {
       id: 7,
       albumId: 3,
       photoId: 6
      },
      13: {
       id: 13,
       albumId: 3,
       photoId: 2
     }
    },
    faves {
       5: { 
        id: 5,
        user_id: 2,
        photo_id: 4
       },
       13: { 
        id: 13,
        user_id: 2,
        photo_id: 3
       }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentPost: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}