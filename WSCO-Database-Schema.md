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

### GET /api/:username/gallery
* View all WSCO post

### POST /api/:username/gallery
* Create new WSCO post

### PUT /api/:username/gallery/:postId
* Edit a WSCO post

### DELETE /api/:username/gallery/:postId
* Delete a WSCO post

## JOURNALS

### GET /api/:username/journals
* View all of a user's journals

### POST /api/:username/journals
* Create a new journal for a user

### PUT /api/:username/journals/:journalTitle
* Edit a user's journal

### DELETE /api/:username/journals/:journalTitle
* Delete a user's journal