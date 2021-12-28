# Sample State

```js
{
    entities: {
        users: { // The current user can only see their own profile and not other users'.
            1: {
                id: 1,
                email: "pkoh@food.com",
                username: "piper_koh",
                restIds: [2, 3], //list of restaurants owned by the user
                reviews: [1, 2, 3],
                rsvps: [3, 4, 6]

            },
        },
        restaurants: {
            20: {
                id: 20,
                ownerId: 2,
                name: "Thirty Madison Park",
                menu: "Wild trout, roasted brussel sprouts",
                address: "30 Madison Park, NY 10002",
                createdAt: "2021-12-12T15:13:50.170Z"
            },
            25: {
                id: 25,
                ownerId: 10,
                name: "Rule of Thirds",
                menu: "Wagyu beef truffle rice",
                address: "20 Grand Street, Brooklyn 20301",
                createdAt: "2021-04-14T10:03:01.130Z"
            },
        },
        reviews: {
            2: {
                id: 2,
                body: "Great food, great service!",
                rating: 5,
                authorId: 11,
                restId: 20,
                createdAt: "2021-05-01T07:28:26.524Z"
            },
            3: {
                id: 3,
                body: "Food was cold!",
                rating: 2,
                authorId: 32,
                restId: 1,
                createdAt: "2021-05-03T08:04:05.033Z"
            },
            8: {
                id: 8,
                body: "Will definitely come back again.",
                rating: 4,
                authorId: 50,
                restId: 43,
                createdAt: "2021-05-04T02:29:07.255Z"
            },
        },
        reservations: {
            3: {
                id: 3,
                userId: 11,
                restId: 24,
                date: 2022/03/10,
                time: 16:00
            },
            4: {
                id: 4,
                userId: 22,
                restId: 4,
                date: 2022/05/20,
                time: 19:00
            },
            5: {
                id: 5,
                userId: 13,
                restId: 5,
                date: 2022/04/10,
                time: 18:00
            }
        },
        fav_restaurants: {
            2: {
                id: 2,
                userId: 44,
                restId: 2,
            },
            5: {
                id: 5,
                userId: 22,
                restId: 38,
            },
            6: {
                id: 6,
                userId: 60,
                restId: 3,
            }
        }
    },
    ui: {
        loading: false,
        modal: "signup" // false if no modal is open
    },
    session: {
        currentUserId: 20,
        fav_restaurants: [44, 15, 30]
    },
    errors: {
        login: ["Please fill out the required information"],
        reviewSubmit: ["Please fill in all fields"],
        rsvpSubmit: ["Please fill in all fields"]
    }
}
```