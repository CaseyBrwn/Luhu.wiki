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
        comments_id: [1,2,3,4,5]
        episode_id: [2,6,7]
  
      },
      2: {
        id: 2,
        show_title: "Planet Earth"
        genre: [5]
        description: "The earth is capured in high def has David A.'s voice smooths over all your worries"
        image_url: "blob:https://www.youtube.com/3982ea89-d961-44a6-9a7c-8cecde688e14"
        comments_id: [6,7,8]
        episode_id: [1,10,12]
      },
      3: {
        id: 3,
        show_title: "Battman",
        genre: [4]
        description: "Battman broods over his dead parents"
        image_url: "https://youtu.be/sA3XwyenBRo"
        comments_id: [null]
        episode_id: [3,14,19]
      }
    },

     episodes: {
      1: {
        id: 1,
        show_id: 2,
        episode_name: "Oceans",
        description: "Explore the deep sea and encounter some really ugly fish",
        aws_connect: "blob:https://www.youtube.com/3982ea89-a6-9a7c-8cecde68",
        image_url: "https://www.example.com/98a9ds8f7afjbkj-sdf"
  
      },
      2: {
        id: 2,
        show_id: 1,
        episode_name: "Space Television",
        description: "Rick and morty watch TV",
        aws_connect: "blob:https://www.youtube.com/3982ea89-d961-44a6-9a7c-8cecde68",
        image_url: "https://www.example.com/98a9ds8f7as-sdfjbkj-sdf"
  
      },
      3: {
        id: 3,
        show_id: 3,
        episode_name: "The Fizzler",
        description: "Battman encounters must confront his arch nemesis the fizzler",
        aws_connect: "blob:https://www.youtube.com/3982ea89-d961-44a6-9a7c-8cecde68",
        image_url: "https://www.example.com/98a9ds8f7as-sdfjbkj-sdf"
  
      },
    },
         Movies: {
      1: {
        id: 1,
        Title: "Forest Gump",
        description: "An unassuming man finds himself inadvertently playing a pivitol role in some of the most important events of the latter half of the twentyth century",
        aws_connect: "blob:https://www.youtube.com/3982ea89-a6-9a7c-8cecde68",
        image_url: "https://www.example.com/98a9ds8f7afjbkj-sdf"
  
      },
      2: {
        id: 2,
        Title: "The Matrix",
        description: "One mans mind is blown in an attempt to eat cereal",
        aws_connect: "blob:https://www.youtube.com/3982ea89-a6-9a7c-8cecde68",
        image_url: "https://www.example.com/98a9ds8f7afjbkj-sdf"
      },
    },

    users: {
      11: {
        id: 11,
        username: "elvis_p",
        userShows: [1,4,5]        
      },
      25: {
        id: 25,
        username: "obama",
        userShows: null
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
        showId: 3,
        body: "This was a lousy show what a waste of my time."        
      },
      25: {
        id: 25,
        userID: 11,
        showId: 2,
        body: "Best show ever"
      }
    },
  }


  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```