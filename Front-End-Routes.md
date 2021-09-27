## Components
* Root
  * App
    * Main Components

## Routes
### Not Logged In:
* `/`
  * SplashPage
    * Navbar
* `login`
  * LoginForm
* `register`
  * RegistrationForm

### Logged In:

* `/login`
  * `SessionForm`
-login existing user (includes button for demo login)

* `/singup`
  * `SessionForm`
-create new account

* `/user/notes`
  * `all notes`
    * `single note`

* `/user/notes/:id`
  * `note form`

* `/user/notebooks`
  * `all notebooks`

* `/user/notebooks/:id/notes`
  * `/user/notebooks/:id/notes/:id`

* `/user/tags/:id/notes`
  * `all notes under this tag`