# Backend Routes

## HTML

* `GET / - StaticPagesController#FrontendIndex`

## API Endpoints
### `users`
* `GET /api/users/:user_id` - returns photos from this user
* `POST /api/users` - sign up

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `photos`
* `GET /api/photos` - returns the Explore/home page with various photos from various users 
* `GET /api/photos/:photo_id` - returns the photo with that photo_id
* `GET /api/photos/:user_id` - returns photos from that user with that user_id
* `POST /api/photos - creates/uploads a photo`
* `PATCH /api/photos/:user_id/:photo_id` - edit a photo's title and/or description if the user_id param matches the user that is logged in
* `DELETE /api/photos/:user_id/:photo_id` - deletes a photo if the user_id param matches the user that is logged in

### `albums`
* `GET /api/albums/:album_id` - returns the album with that id
* `GET /api/albums/:user_id` - returns the albums of that user
* `POST /api/albums` - creates a new album
* `PATCH /api/albums/:user_id/:album_id` - edit an album's title and/or description if the user_id param matches the user that is logged in
* `DELETE /api/albums/:user_id/:album_id` - remove an album if the user_id param matches the user that is logged in

### `comments`
* `POST /api/comments - post a comment on a photo`
* `PATCH /api/comments/:user_id/:comment_id` - edit a comment if the user_id param matches the user that is logged in
* `DELETE /api/comments/:user_id/:comment_id` - remove a comment if the user_id param matches the user that is logged in

### `album_photos`
* `GET /api/album_photos/:album_id` - returns all photos from the album with that id
* `POST /api/album_photos` - creates a new album
* `DELETE /api/album_photos/:user_id/:album_id/:photo_id` - remove a photo from album if the user_id param matches the user that is logged in

### `faves`
* `GET /api/faves/:user_id` - returns all favorited photos of that user
* `POST /api/faves` - adds a new favorited photo
* `DELETE /api/album_photos/:user_id/:album_id/:photo_id` - remove a photo from faves if the user_id param matches the user that is logged in