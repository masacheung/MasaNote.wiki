## Components
* Root
  * App
    * Main Components

## Routes
### Not Logged In:
* `/`
  * SplashPage
    * Navbar

* `/login`
  * LoginForm
    * login existing user (includes button for demo login)

* `/register`
  * RegistrationForm
    * create new account

### Logged In:

* `/user/notes`
  * `NotesIndexContainer`
    * `NontesIndex`

* `/user/notes/:id`
  * `NotesContainer`
    * `NotesIndex`
  * `NotesEditorContainer`
    * `NoteEditor`

* `/user/notebooks`
  * `NotebooksIndexContainer`
    * `NotebooksIndex`

* `/user/notebooks/:id`
  * `NotesContainer`
    * `NotesIndex`
      * Listing only notes that are part of the notebook
  * `NotesEditorContainer`
    * `NoteEditor`

* `/user/tags/`
  * `TagsIndex`

* `/user/tags/tagId`
  * `NotesContainer`
    * `NotesIndex`
      * Listing only notes that are tagged by the tag
  * NotesEditorContainer
    * `NoteEditor`