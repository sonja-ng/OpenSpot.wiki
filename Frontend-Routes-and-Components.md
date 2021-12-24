# Frontend Routes and Components

## Frontend Routes
* `/login` - only available for logged-out users
* `/signup`- only available for logged-out users
* `/index` - homepage
* `/users/:userId` - user profile (renders profile form, reservation component, review component, favorite_restaurants component)
* `/rests/new` - create new restaurant 
* `/rests/:restId` - restaurant profile (renders profile form, reservation calendar component, reviews_index component)
* `/rests/:restId/edit` - update restaurant profile
* `/reviews/new` - write new review
* `/reviews/:reviewId/edit` - edit review (only available for current user whose id matches author_id)
* `/rsvps/:rsvpId` - show page for a single reservation, ideally should be viewable in the user profile so it doesn't need its own page
* `/rsvps/:rsvpId/edit` - update reservation, only available in the current user (with correct user_id)'s profile 

## Components
  * `/login`
     * `Form`
  * `/signup`
     *  `Form`
  * `/index`
     * `SearchBar`
     * `RestaurantsIndex`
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
     * `Banner` //Img banner
     * `RestDetails`
     * `Map`
     * `Calendar`
     * `DeliveryTakeout`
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



