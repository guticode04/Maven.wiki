## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users`
  * displays top tracks
* `POST /api/users`
  * create a new user

### `session`

* `GET /api/session`
  * login
* `POST /api/session`
  * logout

### `tracks`

* `GET /api/tracks`
  * returns a list of tracks
* `GET /api/tracks/:id`
  * returns track
* `POST /api/tracks`
  * add new track
* `PATCH /api/tracks/:id`
  * edit lyrics of tracks

### `Annotations`

* `GET /api/tracks/:id/annotations/:id`
  * returns annotation
* `POST /api/tracks/:id/annotations`
  * create new annotation
* `PATCH api/tracks/:id/annotations/:id`
  * edit annotation
* `DELETE /api/tracks/:id/annotations/:id`
  * delete annotation

### `Comments`

* `GET /api/tracks/:id/comments `
  * returns comments
* `GET /api/annotations/:id/comments`
  * returns comments for an annotation
* `POST /api/tracks/:id/comments`
  * post comment to track
* `POST /api/annotations/:id/comments`
  * post comment to annotation
* `DELETE /api/tracks/:id/comments/:id`
  * delete track page comment
* `DELETE /api/annotations/:id/comments/:id`
  * delete annotation comment

### `Artist`

* `GET /api/artists`
  * returns artists
* `GET /api/artists/:id`
  * returns single artist
* `POST /api/artists`
  * add new artist
* `PATCH /api/artists/:id`
  * edit artist
* `DELETE /api/artists/:id`
  * delete artist

### Albums

* `GET /api/albums`
  * returns albums
* `GET /api/albums/:id`
  * retrieve single album
* `POST /api/albums`
  * add an album
* `PATCH /api/albums/:id`
  * edit album
* `DELETE /api/albums/:id`
  * delete album