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

* `GET /api/tracks/:id/annotations`
  * returns annotations
* `POST /api/tracks/:id/annotations`
  * create new annotation
* `PATCH api/annotations/:id`
  * edit annotation
* `DELETE /api/annotations/:id`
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
* `DELETE /api/comments/:id`
  * delete track page comment
* `DELETE /api/comments/:id`
  * delete annotation comment

### `Artist`

* `GET /api/artists`
  * returns artists
* `GET /api/artists/:id`
  * returns single artist
* `GET /api/artists/:id/tracks`
  * returns all tracks by artist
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
  * returns a single album
* `GET /api/albums/:id/tracks`
  * returns all tracks for album
* `POST /api/albums`
  * add an album
* `PATCH /api/albums/:id`
  * edit album
* `DELETE /api/albums/:id`
  * delete album