# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users - returns the user information of photos
* POST /api/user - sign up

### session
* POST /api/session - log in
* DELETE /api/session - log out 

### photos
* GET /api/photos - returns photos on the Explore page
* GET /api/photos/:id - returns photo with that id
* POST /api/photos - uploads a photo
* PATCH /api/photos/:id - edits a photo
* DELETE /api/photos - removes a photo

### tags
* POST /api/photos/:photo_id/tags- create a tag for a photo
* DELETE /api/photos/:photo_id/tags- delete a tag for a photo

### comments
* POST /api/photos/:photo_id/comments- comment on a photo
* DELETE /api/photos/:photo_id/comments - delete comment on a photo

