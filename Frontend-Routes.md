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

* `/tracks/:track_id`
  * `TrackHeader`
  * `Lyrics`
  * `AnnotationSidebar`
  * `CommentsList`
  * `CommentsListItem`
  * `AnnotationForm`
  * `AnnotationEditForm`

* `/users/:username`
  * `Profile`

* `/new`
  * `TrackForm`

* `/tracks/:track_id/edit`
  * `TrackForm`
  * `EditTrackForm`