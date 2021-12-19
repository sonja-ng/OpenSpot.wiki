# Sample State

```
{
    entities: {
        users: { // The current user can only see their own profile and not other users'.
            1: {
                id: 1,
                email: "pkoh@food.com",
                username: "piper_koh",
                profileImg: "path/profile.png",
            },
        },
        restaurants: {
            20: {
                id: 20,
                ownerId: 2,
                name: "Thirty Madison Park",
                menu: "Wild trout, roasted brussel sprouts",
                address: "30 Madison Park, NY"
                createdAt: "2021-12-12T15:13:50.170Z"
            },
            25: {
                id: 25,
                authorId: 10,
                name: "Thirty Madison Park",
                menu: "Wild trout, roasted brussel sprouts",
                address: "30 Madison Park, NY"
                createdAt: "2021-04-14T10:03:01.130Z"
            },
            39: {
                id: 39,
                authorId: 18,
                body: "canines like me",
                liked: false, 
                likes:  3,
                createdAt: "2021-04-19T05:38:05.674Z"
            },
            42: {
                id: 42,
                authorId: 11,
                body: "A hard day's bite!",
                liked: false, 
                likes: 1,
                createdAt: "2021-05-01T11:31:03.967Z"
            },
            45: {
                id: 45,
                authorId: 18,
                body: "here comes the pun",
                liked: false, 
                likes: 0,
                createdAt: "2021-05-03T01:33:45.896Z"
            }
        },
        replies: {
            2: {
                id: 2,
                parentMeowId: 38,
                body: "Nowhere to go but down, slowly, *puff*!",
                authorId: 11,
                likes: 1,
                createdAt: "2021-05-01T07:28:26.524Z"
            },
            4: {
                id: 4,
                parentMeowId: 38,
                body: "You can run but you can't fly by roadrunner",
                authorId: 18,
                likes: 1,
                createdAt: "2021-05-03T08:04:05.033Z"
            },
            8: {
                id: 2,
                parentMeowId: 42,
                body: "It's a dog eats dog world",
                authorId: 24,
                likes: 0,
                createdAt: "2021-05-04T02:29:07.255Z"
            },
        },
        follows: {
            21: {
                id: 21,
                followerId: 11,
                followeeId: 24
            },
            26: {
                id: 26,
                followerId: 18,
                followeeId: 11
            },
            27: {
                id: 27,
                followerId: 24,
                followeeId: 11
            },
            30: {
                id: 30,
                followerId: 18,
                followeeId: 24
            }
        },
    },
    ui: {
        loading: false,
        modal: "signup" // false if no modal is open
    },
    session: {
        currentUserId: 11,
        currentLikes: [11, 18] // we only show the actual likers/liked meows of max one meow, reply, or user at a time (and when we have the opportunity to make another request for that information which can populate this array)
    },
    errors: {
        login: ["OOPS! it seems something went wrong"],
        meowSubmit: ["Acme's budget has been cut! A meow must be less than 280 characters."]
    }
}
```