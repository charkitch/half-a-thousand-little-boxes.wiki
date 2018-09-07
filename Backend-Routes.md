# HTML

```
GET / StaticPagesController#root 
```

# API Endpoints

### `users`
* `GET /api/user/:userid` - for users show page
* POST /api/users` - sign up for new users, get to create.

## `session`
* `POST /api/session` -log in, session contr create. 
* `DELETE /api/session` - log out, session contr destroy. 

## `photos`
* `GET /api/photos/:id` -for photo show page
* `GET /api/users/:id/photos` - This should be nested so we can show all users photos?
* `POST /api/photos' - create a new photo
* `DELETE /api/photos/:id` - delete this photo


PATCH /api/chirps/:id - edit a chirp
DELETE /api/chirps/:id - remove a chirp
## `tags`
