```
{
    entities: {
        users: {
            11: {
                id: 11,
                username: "i_love_dogs",
                email: "bark123@gmail.com,
                photos: [1, 3],
                likes: [3],        
            },
            25: {
                id: 25,
                username: "nature_is_cool",
                email: "earthfirewaterwind@gmail.com,
                photos: [10],     
                likes: [10],   
            }
        },
        photos: {
            1:  {
                id: 1,
                body: "My poodle's first birthday!",
                photographerId: 11,
                userLikes: [],
            },
            3:  {
                id: 3,
                body: "Clifford The Big Red Dog.",
                photographerId: 11,
                userLikes: [11],
            },
            10: {
                id: 10,
                body: "The cold desert at night.",
                photographerId: 25,
                userLikes: [25],
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 11 }
}
```