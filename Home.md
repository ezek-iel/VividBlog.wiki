# Overview

Vividblog is an api for managing blogs with user authentication built on RESTful principles. 
# Setting up

Vividblog is built using Flask-RESTful and uses marshmallo for data serialisation and validation. 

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

You can generate random hashes here

4. Run the app

```bash
./auto/boot.bat # Windows
./auto/boot.sh #Linux/MacOS
```

# Responses

The following are the types of responses to be expected from this api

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
| `/api/v1/users`                | POST, GET         | Deals with a list of use                     |            |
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

| Endpoint        | Available Methods | Description |
| --------------- | ----------------- | ----------- |
| `/api/v1/blogs` | GET, POST         |             |
