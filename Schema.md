Users
	
id integer, not null, primary key

	username string, not null, unique

	password_digest, string, not null

	session_token string, not null

	created_at datetime, not null

	updated_at datetime, not null


Images

	id integer, primary key, not null

	url string, not null

        description text

	user_id integer, not null, foreign key

Albums

	id integer, primary key, not null

        name string, not null

	user_id integer, foreign key, not null

Comments

	id integer, not null, primary key

	user_id integer, not null, foreign key

	image_id integer, not null, foreign key

	body text, not null