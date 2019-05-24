## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
    + `/login`
     + `SessionForm`
    + `/signup`
     + `SessionForm`
+ `/Shows`
  + `ShowIndex`
+ `/users/:userId`
  + `My Shows`
+ `/Shows/:showId`
  + `ShowShowPage`
  + `EpisodeIndex`
+ `/Show/:showId/:episodeId`
  + `EpisdoePlayPage`    
+ `/Show/:showID/comments/post`
  + `Comment Form`