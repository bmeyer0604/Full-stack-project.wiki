```
{
	entities: {
		user: {
			1: {
				id: 1,
				username: pwnyurmum
			},
			2: {
				id: 2,
				username: Leroy_jenkins
			}
		},
		images: {
			1: {
				id: 1,
				user_id: 1,
                                description: "stuff",
				url: "http://imgur.com/1"
			},
			2: {
				id: 2,
				user_id: 2,
                                description: "a cat",
				url: "http://imgur.com/2"
			},
			3: {
				id: 3,
				user_id: 2,
                                description: "something else",
				url: "http://imgur.com/3"
			}
		},
		albums: {
			1: {
				id: 1,
                                name: "This is an album.",
				user_id: 2,
			}
		},
		comments: {
			1: {
				id: 1,
				user_id: 1,
				image_id: 1,
				body: “This is the dumbest picture ever”
			},
			2: {
				id: 2,
				user_id: 2,
				image_id: 1,
				body: “no u”
			},
			3: {
				id: 3,
				user_id: 2,
				image_id: 1,
				body: “gtfo loser”
			},
			4: {
				id: 4,
				user_id: 1,
				image_id: 2,
				body: “This is the best picture ever!!!1”
			}
		}
	},
	ui: {
		loading: true/false
	},
	errors: {
		login: [“Incorrect username/password”]
	},
	session: {currentUserId: 1}
}
```