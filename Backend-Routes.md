### Users
* GET /api/users - returns the user information consisting of email, password and phone number.
* POST /api/users - Account Creation page

### Session
* POST /api/session - log in
* DELETE /api/session - log out

### Genres
* GET /api/genre/:id - returns the genre index
* GET /api/media/:id - returns genre by id

### MyList
* GET /api/mylist- shows all lists made by user
* GET /api/mylist/:id - return specific list made by user
* POST /api/mylist - creates new list
* DELETE /api/mylist/:id - removes a list
* PATCH /api/mylist/:id - edit a list

### Movies
* GET /api/movies - returns the movie index
* GET /api/movies/:id - returns movie by id



