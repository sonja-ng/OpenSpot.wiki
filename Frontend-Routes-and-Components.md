## Frontend Routes

### For everyone
* `/index` - homepage

### Only for Logged-out Users
* `/login` 
* `/signup`

### Only for Logged-in Users
* `/users/:userId` - user profile (renders profile form, reservation component, review component, favorite_restaurants component)
* `/rests/new` - create new restaurant
* `/rests/:restId` - restaurant profile (renders profile form, reservation calendar component, reviews_index component)
* `/rests/:restId/edit` - update restaurant profile (only if current user's id is same as owner_id)
* `/reviews/new` - write new review (only for logged in users)
* `/reviews/:reviewId/edit` - edit review (only if current user's id is same as author_id)
* `/rsvps/:rsvpId` - show page for a single reservation, ideally should be viewable in the user profile so it doesn't need its own page
* `/rsvps/:rsvpId/edit` - update reservation, only available in the current user (with correct user_id)'s profile 

## Components
  * `/login`
     * `Login Form`
  * `/signup`
     *  `Signup Form`
  * `/index`
     * `SearchBar`
     * `RestaurantsHighlights1`  (On OpenTable's homepage, it has rows of restaurants listed under different themes, like 'New Years Dinner', 'Pickup and Delivery', etc. so I am rendering each theme as a component
     * `RestaurantsHighlights2`
     * `RestaurantsHighlights3`
  * `/users/:userId`
     * `Form`
     * `RsvpsIndex`
        * `RsvpIndexItem`
     * `ReviewsIndex`
        * `ReviewIndexItem`
     * `FavRestsIndex`
        * `FavRestIndexItem`
     * `MyRestIndex`
        * `MyRestIndexItem`
  * `/rests/new`
     * `RestForm`
  * `/rests/:restId`
     * `Header` //this includes the image banner
     * `MenuDetails`
     * `Map`
     * `Calendar`
     * `RightSideBar`
     * `ReviewsIndex`
        * `ReviewIndexItem`
  * `/rests/:restId/edit`
     * `RestForm`
  * `/rests/:restId/reviews/new`
    * `ReviewForm`
  * `/reviews/:reviewId/edit`
    * `ReviewForm`
  * `/rsvps/new`
    * `RsvpForm`
  * `/rsvps/:rsvpId/edit`
    * `RsvpForm`