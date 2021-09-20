## HTML
* GET / StaticPagesController#root

## users
* GET /api/users/:id - returns the user information and displayed all notes including notebooks
* POST /api/users - sign up

## session
* POST /api/session - log in
* DELETE /api/session - log out

## notes
* GET /api/notes - returns all notes
* GET /api/notes/:id - display a note
* POST /api/notes - creates a single note
* PATCH /api/notes/:id - edit a note
* DELETE /api/notes/:id - destroy a note

## notebooks
* GET /api/notebooks - return all notebooks
* GET /api/notebooks/:id - returns a single notebook
* POST /api/notebooks - creates a new notebook
* DELETE /api/notes/:id - destroy a note

## tags
* GET /api/tags - return all tags
* GET /api/tags/:id - returns a single tag
* POST /api/tags - creates a new tag
* DELETE /api/tags/:id - destroy a tag