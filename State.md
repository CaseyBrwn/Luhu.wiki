```js
{
  Luhu: {
    shows: {
      1: {
        id: 1,
        show_title: "Rick and Morty",
        genre: [2],
        description: "Rick and Morty go on adventures and debate existence in this fun for the whole family cartoon",
        image_url: "blob:https://www.youtube.com/3982ea89-d961-44a6-9a7c-8cecde688e14",
  
      },
      2: {
        id: 2,
        show_title: "Planet Earth"
        genre: [5]
        description: "The earth is capured in high def has David A.'s voice smooths over all your worries"
        image_url: "blob:https://www.youtube.com/3982ea89-d961-44a6-9a7c-8cecde688e14"
      },
      3: {
        id: 3,
        show_title: "Battman",
        genre: [4]
        description: "Battman broods over his dead parents"
        image_url: "https://youtu.be/sA3XwyenBRo"
      }
    },

    users: {
      11: {
        id: 11,
        username: "elvis_p",
        myShows: [1,4,5]        
      },
      25: {
        id: 25,
        username: "obama",
        myShows: null
      }
    },

        Genres: {
      1: {
        id: 1,
        Genre: "Action",       
      },
      2: {
        id: 2,
        Genre: "Comedey",       
      },
    },

    Comments: {
      21: {
        id: 21,
        userID: 25,
        videoId: 3,
        body: "This was a lousy show what a waste of my time."        
      },
      25: {
        id: 25,
        userID: 11,
        videoId: 2,
        body: "Best show ever"
      }
    },
  }





  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```