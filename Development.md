## Setup Environment Variables
Create a `.env` file in the root directory with the following lines
```
MONGODB_URI = "mongodb://localhost:27017/${law_db_name}"
JWT_SECRET = "${Jwt_secret}"
PORT = 5000
```
where law_db_name is your custom database name, Jwt_secret can be any string

Then checkout to the `dev` branch
```
git checkout dev
```

## Locally
### Setup a Mongo database
Check this [guide](https://www.mongodb.com/docs/manual/introduction/) to setup a Mongo database and Atlas for easy development
### Setup development environment
After you have setup a Mongo database

1. Install dependencies
```
npm install --legacy-peer-deps
```
2. Run the program
```
npm run dev
```
3. Start your development!

## Dev container
Recommended using [Visual Studio Code](https://code.visualstudio.com/) for development in container. Check this [document](https://code.visualstudio.com/docs/devcontainers/containers) for setting up a dev container.

1. From VS Code command palette, type "Reopen" and choose "Dev Containers: Reopen in Containers" option

  ![Dev Container option](https://github.com/law-assist/DACN-242/wiki/image/reopen-in-container-option.png)

2. Now, you can start developing normally after dev container finish building like on your local machine! It included a Mongo extension for database inspect and a Postman extension for API testing

## Database
Create a admin user at [http://localhost:5000/auth/register](http://localhost:5000/auth/register) with body
```
{
    "fullName": "${fullname}",
    "email": "${email}",
    "phoneNumber": "${phone}",
    "password": "${password}",
    "role": "admin"
}
```

Login after register at [http://localhost:5000/auth/login](http://localhost:5000/auth/login) with body
```
{
    "email": "${email}",
    "password": "${password}"
}
```

Email and password are the same as what you registered above. If succeed, you can see a Jwt token in the response body

Use the Jwt token for authentication, then you can populate the database by using the API at [http://localhost:5000/crawler/auto/all](http://localhost:5000/crawler/auto/all)