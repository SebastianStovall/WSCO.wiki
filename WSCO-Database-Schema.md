![WSCO dbScehma](https://github.com/SebastianStovall/WSCO/assets/124630643/4cf6cc6c-d044-486f-b254-2df07c6a25c0)


[Link to Db Schema on DrawSQL](https://drawsql.app/teams/teamsebass/diagrams/wsco)

# Backend Routes

## Users

### GET /api/users
* Returns the information for all users

### GET /api/users/:id
* Returns the information for one user

## Sessions

### GET /api/auth/
* Returns the information for the logged in user

### POST /api/auth/signup
* Signs a new user up

### POST /api/auth/login
* Logs in a user

### DELETE /api/auth/
* Logs out a user

## POSTS

### GET /api/:username/:gallery
* View all WSCO post

### POST /api/:username/:gallery
* Create new WSCO post



