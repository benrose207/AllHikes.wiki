Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Homepage`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/trail/:trail_name`
  * `TrailComponent`
    * `ReviewForm`
    * `ReviewFeed`
      * `ReviewItem`
* `/parks/:park_name`
  * `ParkComponent`
  * `TrailIndex`
    * `TrailIndexItem`
* `/members/:id`
  * `ProfileComponent`
* `/members/:id/reviews`
  * `ReviewFeed`
    * `ReviewItem`
* `/my/profile/edit`
  * `ProfileForm`
* `/my/reviews/:id/edit`
  * `ReviewEditForm`