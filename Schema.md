Users
	
Id integer, not null, primary key

	Username string, not null, unique

	Password_digest, string, not null

	Session_token string, not null

	Created_at datetime, not null

	Updated_at datetime, not null


Images

	Id integer, primary key, not null

	url string, not null

	user_id integer, not null, foreign key

Albums

	Id integer, primary key, not null

	User_id integer, foreign key, not null

Comments

	id integer, not null, primary key

	User_id integer, not null, foreign key

	Image_id integer, not null, foreign key

	Body text, not null


```
{
	Entities: {
		User: {
			1: {
				Id: 1,
				Username: pwnyurmum
			},
			2: {
				Id: 2,
				Username: Leroy_jenkins
			}
		},
		Images: {
			1: {
				Id: 1,
				User_id: 1,
				url: http://imgur.com/1
			},
			2: {
				Id: 2,
				User_id: 2,
				url: http://imgur.com/2
			},
			3: {
				Id: 3,
				User_id: 2,
				url: http://imgur.com/3
			}
		},
		Albums: {
			1: {
				Id: 1,
				User_id: 2,
				url: http://imgur.com/Leroy_jenkins
			}
		},
		Comments: {
			1: {
				Id: 1,
				User_id: 1,
				Image_id: 1,
				Body: “This is the dumbest picture ever”
			},
			2: {
				Id: 2,
				User_id: 2,
				Image_id: 1,
				Body: “no u”
			},
			3: {
				Id: 3,
				User_id: 2,
				Image_id: 1,
				Body: “gtfo loser”
			},
			4: {
				Id: 4,
				User_id: 1,
				Image_id: 2,
				Body: “This is the best picture ever!!!1”
			}
		}
	},
	Ui: {
		Loading: true/false
	},
	Errors: {
		Login: [“Incorrect username/password”]
	},
	Session: {currentUserId: 1}
}
```