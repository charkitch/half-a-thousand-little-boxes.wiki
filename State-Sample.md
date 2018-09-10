
Not sure where taggings should live. Will need in state to represent on photos if get to that part of bonus. Profile page will come from the user takenPhotoIds array and the homepage will come from the user followingIds array. 
```
{
  entities: {
    photos: {
      1: {
        id: 1,
        caption: "The Monolith at Yosemite",
        photographerId: 37,
        likersID: [37]
      },
      2: {
        id: 2,
        caption: "The Monolith at Tycho",
        photagrapherId: 2001,
      },
      3: {
        id: 3,
        caption: "The Monolith at the UN",
        authorId: 2001,
        likersId: [37]
      }
    },
    users: {
      2001: {
        id: 2001,
        username: "Heywood Floyd",
        takenPhotoIds: [2, 3],
        icon Url: "good profile pic photo url"
        following_ids [37],
        followee: [37], 
      },
      37: {
        id: 37,
        username: "Ansel Adams",
        takenPhotoIds: [2],
        likedChirpIds: [1, 3],
        imgUrl: 'probably a url of him in a hat'
        following_ids: [2001, 742],
        followeeIds: [37],
      }
    }
  },
 
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 2001 }
}
```
