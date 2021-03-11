# HTML
* GET / - StaticPagesController#root

# API Endpoints

## users
* GET /api/users/:id - Display a user's page (SHOW page)
* POST /api/users - Sign up a new user
* PATCH /api/users/:id

## session
* POST /api/session - Log in a user
* DELETE /api/session - Log out a user

## songs
* GET /api/songs - Display all songs (INDEX page)
* GET /api/songs/:id - Display a song (SHOW page)
* GET /api/:user_id/songs - Display all the songs created by a specific user's (nested INDEX page)
* POST /api/songs - Create a song
* PATCH /api/songs/:id - Edit a song
* DELETE /api/songs/:id - Delete a song

## comments
* GET /api/:song_id/comments - Display all comments for a specific song (nested INDEX page)
* POST /api/:song_id/comments - Post a Comment
* PATCH /api/:songs_id/comments/:id - Edit a Comment
* DELETE /api/:songs_id/comments/:id - Delete a song





