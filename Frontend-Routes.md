Our components are organized as follows:

* `Root`
  * `App`
    * `MainNav`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `MainNav` and `Footer`.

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