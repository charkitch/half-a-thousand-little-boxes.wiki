# HTML

```
GET / StaticPagesController#root 
```

# API Endpoints

### `users`
* `GET /api/user/:userid` - for users show page
* `POST /api/users` - sign up for new users, get to create.
  ## `followings`
        * `DELETE /api/users/followings` - to destroy follow
        * `POST /api/users/followings` - to create follows

## `session`
* `POST /api/session` -log in, session contr create. 
* `DELETE /api/session` - log out, session contr destroy.


## `photos`
* `GET /api/photos/:id` -for photo show page
* `GET /api/users/:id/photos` - This should be nested so we can show all the photos belonging to that nested user? Not sure how to limit but will know in the future.
* `POST /api/photos` - create a new photo
* `DELETE /api/photos/:id` - delete this photo
* `GET /api/photos` - need something like this for home-feed but not sure how to manage request.

#bonus
## `tags`
* `GET /api/tags/:id` -for finding all the photos tagged one thing. 
Regular tags on photo would be pulled up along with the they belonged to. Discover will something with tags, either possibly showing a randomized sample of photos with different tags for diversity?

