{

    entities: {
        users: {
            1: {
                id: 1,
                email: "abc@abc.com",
                name: "aaa bbb",
                joined: "June 2021" 
            },
            2: {
                id: 2,
                name: "ccc ddd",
                joined: "June 2021"
            },
            3: {
                id: 3,
                name: "eee fff",
                joined: "June 2021"
            },
        },
        leels: {
            10: {
                id: 10,
                authorId: 1,
                body: "I love it!",
                liked: true, 
                likes: 1, 
                createdAt: "2021-06-10T10:10:10.000Z"
            },
            11: {
                id: 11,
                authorId: 2,
                body: "I like it!",
                liked: true, 
                likes: 2,
                createdAt: "2021-06-11T11:11:11.000Z"
            },
            12: {
                id: 12,
                authorId: 3,
                body: "I enjoyed it!",
                liked: false, 
                likes:  3,
                createdAt: "2021-06-12T12:12:12.000Z"
            },
        },
        follows: {
            21: {
                id: 21,
                followerId: 1,
                followeeId: 2
            },
            22: {
                id: 22,
                followerId: 2,
                followeeId: 3
            },
            23: {
                id: 23,
                followerId: 3,
                followeeId: 1
            },
        },
        replies: {
            1: {
                id: 1,
                parentleelId: 10,
                body: "Very good!",
                authorId: 3,
                likes: 2,
                createdAt: "2021-06-13T13:13:13.000Z"
            },
            2: {
                id: 2,
                parentleelId: 11,
                body: "Thank you!",
                authorId: 1,
                likes: 2,
                createdAt: "2021-06-14T14:14:14.000Z"
            },
            3: {
                id: 3,
                parentleelId: 12,
                body: "Have a good one!",
                authorId: 2,
                likes: 2,
                createdAt: "2021-06-15T15:15:15.000Z"
            },
        },
    },
    ui: {
        loading: false,
        modal: "signup"
    },
    session: {
        currentUserId: 1,
        currentLikes: [10]
    },
    errors: {
        login: ["please enter valid log-in information!"],
        leelSubmit: ["Please submit less than 280 characters."]
    }
}
