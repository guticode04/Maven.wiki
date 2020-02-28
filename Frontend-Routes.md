Components organized as follows:
 * `Root`
   * `App`
     * `HeaderNav`
     * (main component goes here)
     * `Footer`

The following routes, defined in `App`, will render between `HeaderNav` and `Footer`:
* `/`
     * `Home`
     * `/#top-tracks`
       * `TopTracksIndex`

* `/login`
  * `SessionForm`

* `/signup`
  * `SignUpForm`

* `/:trackName`
  * `TrackHeader`
  * `Lyrics`
  * `AnnotationSidebar`
  * `CommentsList`
  * `CommentsListItem`

* `/users/:username`
  * `Profile`

* `/new`
  * `SongForm`

* `/:trackName/edit`
  * `TrackForm`
  * `EditTrackForm`