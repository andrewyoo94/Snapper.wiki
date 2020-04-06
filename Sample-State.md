```
{
    entities: {
        users: {
            11: {
                id: 11,
                username: "i_love_dogs",
                userPhotoIds: [1, 3], 
                userCommentIds: [1, 3], 
            },
            25: {
                id: 25,
                username: "nature_is_cool",
                userPhotoIds: [10], 
                userCommentIds: [10], 
            }
        },
        photos: {
            1:  {
                id: 1,
                description: "My poodle's first birthday!",
                photographerId: 11,
                tagIds: [],
                commentIds: [],
            },
            3:  {
                id: 3,
                description: "Clifford The Big Red Dog.",
                photographerId: 11,
                tagIds: [],
                commentIds: [],
            },
            10: {
                id: 10,
                description: "The cold desert at night.",
                photographerId: 25,
                tagIds: [],
                commentIds: [],
            }
        },        
        tags: {
            11: {
                id: 11,
                photo_id: 3,
                name: "dog",
            },
            25: {
                id: 25,
                photo_id: 10,
                name: "desert",
            }
        },
        comments: {
            46: {
                id: 46,
                user_id: 25,
                photo_id: 3,
                body: "Looks just like the cartoon!",
            },
            14: {
                id: 14,
                user_id: 11,
                photo_id: 10,
                body: "Awesome picture of the desert.",
            }
        },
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