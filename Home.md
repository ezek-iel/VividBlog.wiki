# Overview

Vividblog is an api for managing blogs with user authentication built on RESTful principles. 
# Setting up

Vividblog is built using [Flask-RESTful]([Flask-RESTful — Flask-RESTful 0.3.10 documentation](https://flask-restful.readthedocs.io/en/latest/))and uses [Marshmallo]([marshmallow: simplified object serialization — marshmallow 3.21.1 documentation](https://marshmallow.readthedocs.io/en/stable/)) for data serialisation and validation. 

1. First set up your virtual environment using a version of python. More information of how to set up a virtual environment is here

```bash
python3 -m venv .venv
```

2. Then install all required dependancies in the `requirements.txt` file in the root directory

```bash
pip install -r requirements.txt
```

3. Create a `.env` file like this

```env
DEV_DATABASE_URL=sqlite:///blog.db
TESTING_DATABASE_URL=sqlite:///blog_test.db
SECRET_KEY=a_random_hash
FLASK_CONFIG=default
SERVER_URL=http://127.0.0.1:5000/api/v1
JWT_SECRET_KEY=a_random_hash
JWT_ACCESS_TOKEN_EXPIRES=30
```

You can generate random hashes [here]([Generate Random MD5 Hashes - Online Hash Tools](https://onlinehashtools.com/generate-random-md5-hash)) 

4. Run the app

```bash
./auto/boot.bat # Windows
./auto/boot.sh #Linux/MacOS
```

# Auth

Authentication is by [JWT](https://dev.to/jaypmedia/jwt-explained-in-4-minutes-with-visuals-g3n)

__Login Authentication endpoint__: `/api/v1/auth/login` __(POST)__
__Signup Authentication endpoint__: `/api/v1/user` __(POST)__

__Request__:

```json
{
	"username" : "Ezekiel",
	"password" : "mypassword"
}
```

__Response__:

```json
{
	"access_token": "An access token to use in your header"
}
```

By default a JWT only lasts for 30 minutes. but you can change it in your `.env` file 

```env
JWT_ACCESS_TOKEN_EXPIRES=<random number>
```

# Responses

The following are the types of responses to be expected from this api

>[!Note]
>Wherever null was recorded as a response and there was a __200__ status code, this automatically returns this 200 message


## 404

Returned when a requested resource is not found

```json
{
	"message": "Not found"
}
```

## 200

Returned when an operation is succesful but no response is returned

```json
{
	"Message": "Operation Succesful"
}
```

# 401

Returned when no valid credentials are provided

```json
{
	"msg": "Token has expired"
}
```

# Endpoints

The following are the endpoints that exists on the api

An endpoint communicates two things

1. The Request Payload - Data sent from the client to the server
2. The Response Payload - Data sent from the server to the client

## User Endpoints

| Endpoints                      | Available Methods | Description                                  | Parameters |
| ------------------------------ | ----------------- | -------------------------------------------- | ---------- |
| `/api/v1/users`                | POST, GET         | Deals with a list of users                   |            |
| `/api/v1/users/<userid>`       | GET, PUT, DELETE  | Deals with an individual user                |            |
| `/api/v1/users/<userid>/blogs` | GET               | Deals with the blog of a particular user lar |            |

### `/api/v1/users`

#### POST

__Description__: Create a new User

__Request__: 

```json
{
"username" : "John Doe",
"emailaddress" : "johndoe@gmail.com",
"password": "drowssap",
"title": "Technical Writer"
}
```

__Response__

```json
null
```

#### GET

__Description__: Get all users

__Query Parameters__: 
-  __currentPage__: The current page of the response
- __itemsPerPage__:  The number of items in a particular page
- __username__: Search query by username

__Request__: 

```json
null
```

__Response__

```json
{
	"users": [
		{
			"id": "d68336df-fd93-4eb3-9ceb-d89d0ffed3b9",
			"username": "Taylor",
			"emailaddress": "anthonyjones@gomez.net",
			"title": "Beginner",
			"followers": 0,
			"avatar_url": "https://www.gravatar.com/anthonyjones@gomez.net",
			"date_joined": "2021-06-24T07:50:08",
			"user_url": "http://127.0.0.1:5000/api/v1/users/d68336df-fd93-4eb3-9ceb-d89d0ffed3b9"
		},
		{
			"id": "b205a62c-5c0d-49de-bcad-12f05866500a",
			"username": "Scott",
			"emailaddress": "jeremypatterson@butler-rojas.com",
			"title": "Beginner",
			"followers": 0,
			"avatar_url": "https://www.gravatar.com/jeremypatterson@butler-rojas.com",
			"date_joined": "2023-01-07T05:53:38",
			"user_url": "http://127.0.0.1:5000/api/v1/users/b205a62c-5c0d-49de-bcad-12f05866500a"
		},
		{
			"id": "c6f31af9-f16d-47c2-8b4b-e944e99d449e",
			"username": "Richard",
			"emailaddress": "breannarobinson@robinson.com",
			"title": "Beginner",
			"followers": 0,
			"avatar_url": "https://www.gravatar.com/breannarobinson@robinson.com",
			"date_joined": "2022-01-24T00:27:54",
			"user_url": "http://127.0.0.1:5000/api/v1/users/c6f31af9-f16d-47c2-8b4b-e944e99d449e"
		}
	],
	"total_pages": 67,
	"page": "1",
	"page_number": 3,
	"next_page": "http://127.0.0.1:5000/api/v1/users?page=2&page_size=3",
	"previous_page": null
}
```


### `/api/v1/users/<userid>
`
#### GET

__Description__: Get a Single user

__Request__: 

```json
null
```

__Response__

```json
{
	"id": "4ce8900c-efb9-4cec-a84c-18f0155d0c04",
	"username": "Ezekiel",
	"emailaddress": "ezekiel@ezekiel.com",
	"title": "Technical Writer",
	"followers": 0,
	"avatar_url": "https://www.gravatar.com/ezekiel@ezekiel.com",
	"date_joined": "2024-03-23T20:56:55.396516"
}
```



#### PUT (auth_required)

__Description__: Update a user's Information

__Request__: 

```json
{
  "username": "string",
  "email": "user@example.com",
  "password": "string"
}
```

__Response__

```json
null
```


#### DELETE (auth_required)

__Description__: Delete a particular user

__Request__: 

```json
null
```

__Response__

```json
null
```

### `/api/v1/users/<userid>/blogs`

#### GET

__Description__: Get the blogs of a particular user

__Request__: 

```json
null
```

__Response__

```json
{
	"blogs": [
		{
			"id": "2fe18705-bd2b-4dee-8aea-beb83ceca018",
			"title": "a New Blog Post",
			"post": "This is the post for a new blog post",
			"created": "2024-03-24T09:48:51.560375",
			"updated": null,
			"likes": 0,
			"comments_number": 0,
			"author_id": "4ce8900c-efb9-4cec-a84c-18f0155d0c04",
			"blog_url": "http://127.0.0.1:5000/api/v1/blogs/2fe18705-bd2b-4dee-8aea-beb83ceca018",
			"author_url": "http://127.0.0.1:5000/api/v1/users/4ce8900c-efb9-4cec-a84c-18f0155d0c04"
		}
	]
}
```

## Blog Endpoints

| Endpoint                                      | Available Methods | Description                                   |
| --------------------------------------------- | ----------------- | --------------------------------------------- |
| `/api/v1/blogs`                               | GET, POST         | Dealing with a list of blo                    |
| `/api/v1/blogs/<blogid>`                      | GET, PUT, DELETE  | Dealing with a particular b                   |
| `/api/v1/blogs/<blogid>/comments`             | GET, POST         | Dealing with a blog's coments                 |
| `/api/v1/blogs/<blogid>/comments/<commentid>` | GET, PUT, DELE    | Dealing with a comment of a particulatr blog. |
### `/blogs`

#### POST (auth required)

__Description__: Add a blog

__Request__:

```json
{
	"title": "a New Blog Post about ik",
	"post": "This is the post for a new blog post",
	"author_id": "4ce8900c-efb9-4cec-a84c-18f0155d0c04"
}
```

__Response__:

```json
null
```

#### GET

__Description__: Get all blogs
__Query Parameters__: 
-  __currentPage__: The current page of the response
- __itemsPerPage__:  The number of items in a particular page
- __username__: Search query by username

__Request__:

```json
null
```

__Response__:

```json
{
	"blogs": [
		{
			"id": "e667bc83-8fcd-41b4-a4e1-e14866a76063",
			"title": "Force five summer Mr.",
			"post": "Show approach case edge boy point third until. Kid often meeting including speak.\nCourt certain challenge enjoy. Local model possible many thus response science over.\nTest throughout expect. Ability their feeling nation memory heavy peace trade. Though simple attention fall single.",
			"created": "2024-02-14T00:00:42",
			"updated": null,
			"likes": 12,
			"comments_number": 0,
			"author_id": "30c4dd33-3ecb-463e-a9b3-16f5692d69f9",
			"blog_url": "http://127.0.0.1:5000/api/v1/blogs/e667bc83-8fcd-41b4-a4e1-e14866a76063",
			"author_url": "http://127.0.0.1:5000/api/v1/users/30c4dd33-3ecb-463e-a9b3-16f5692d69f9"
		},
		{
			"id": "abf8c8c4-185b-4354-8692-639438cf5ee7",
			"title": "Personal herself go stock tax.",
			"post": "Although move man evening. Hundred wear price agency research.\nTrip serve happy change enter official themselves. Raise event statement this window thing.\nHowever indicate because rise college seat. Stay third threat others. Activity run thing best.",
			"created": "2024-02-16T23:37:43",
			"updated": null,
			"likes": 8,
			"comments_number": 2,
			"author_id": "1d509239-21ca-4454-ad5b-e54db54ab374",
			"blog_url": "http://127.0.0.1:5000/api/v1/blogs/abf8c8c4-185b-4354-8692-639438cf5ee7",
			"author_url": "http://127.0.0.1:5000/api/v1/users/1d509239-21ca-4454-ad5b-e54db54ab374"
		}
	],
	"total_pages": 501,
	"page": 1,
	"page_number": 2,
	"next_page": "http://127.0.0.1:5000/api/v1/blogs?currentPage=2",
	"previous_page": null
}
```

### `/blogs/<blogid>`

#### PUT (auth_required)

__Description__: update a particular blog
__Request__

```json
{
	"title": "a New Blog Post about ik",
	"post": "This is the post for a new blog post",
	"author_id": "4ce8900c-efb9-4cec-a84c-18f0155d0c04"
}
```

__Response__

```json
null
```

#### GET
__Description__: Get a particulare blog
__Request__

```json
null
```

__Response__

```json
{
	"id": "0c1d5bbe-25e1-453d-a910-9e6503a60013",
	"title": "Provide control though.",
	"post": "Staff note represent college house news. Minute pattern shake may road provide treatment build. Rock everything no pick party color. Role about ahead answer three.\nActivity can civil wife within join would significant. Hit sing away professional argue per able. Area never scene few economy or.\nSuccessful positive month laugh. Tree close collection over drug Mr. Its who red particular artist group represent. Bar enjoy system focus fast.",
	"created": "2024-01-25T12:02:39",
	"updated": null,
	"likes": 1,
	"comments_number": 2,
	"author_id": "2ce20fc5-88fd-4f91-b6d8-d310a14510f5",
	"comments_url": "http://127.0.0.1:5000/api/v1/blogs/0c1d5bbe-25e1-453d-a910-9e6503a60013/comments"
}
```

#### DELETE (auth_required)

__Description__: Delete a particular blog

__Request__

```json
null
```

__Response__

```json
null
```

### `/blog/<blogid>/comments`

#### POST (auth_required)

__Description__: Create a comment for a blog

__Request__

```json

```

__Response__

```json
null
```

#### GET 

__Description__: Get comments for a blog

__Request__

```json
null
```

__Response__

```json
{
	"No of comments": 2,
	"comments": [
		{
			"id": "1d784b02-fd30-426a-98e9-095a94cae418",
			"message": "Structure community protect performance impact parent a bed seat group everyone sister.",
			"author_id": "c79e9131-4db2-4288-89ca-a61af26b5b56",
			"blog_id": "519e9264-7e18-4a52-8f08-eec9ccbb8eb8",
			"date_written": "2024-02-01 13:23:48"
		},
		{
			"id": "bd301086-b0ba-4ebd-9b58-7377229035cf",
			"message": "Whether final already together single happy player national professional every our fire strong write reveal.",
			"author_id": "9ab65189-755d-4cc7-8863-b271b24a3bd4",
			"blog_id": "519e9264-7e18-4a52-8f08-eec9ccbb8eb8",
			"date_written": "2024-03-02 22:01:45"
		}
	]
}
```

### `/blog/<blogid>/comments/<commentid>`

#### GET

__Description__: Get a particular comment from a particular blog

__Request__: 

```json
null
```

__Response__: 

```json
{
	"id": "1d784b02-fd30-426a-98e9-095a94cae418",
	"message": "Structure community protect performance impact parent a bed seat group everyone sister.",
	"author_id": "c79e9131-4db2-4288-89ca-a61af26b5b56",
	"blog_id": "519e9264-7e18-4a52-8f08-eec9ccbb8eb8",
	"date_written": "2024-02-01 13:23:48"
}
```

#### DELETE (auth_required)

__Description__: Delete a particular comment for a particular blog

__Request__: 

```json
null
```

__Response__:

```json
null
```


