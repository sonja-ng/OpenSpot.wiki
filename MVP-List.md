# MVP List

OpenSpot is a clone of OpenTable, an online restaurant-reservation application that allows users to find dining spots, make reservations, and give ratings and reviews that are viewable by everyone.

## 1. Hosting on Heroku (1 day)

## 2. Splash/Authentication (3 days)
* Everyone can view landing page and restaurant pages, but they cannot make reservations or edit any reviews without logging in. 
* Users can create new accounts, log into and out of their accounts, and delete their own account.
* Users have the option to log in with a demo account and access all site functionalities.
* On the signup page, users will be asked for basic personal information that will be saved to the database. They are allowed to make changes to their profile at any point in the future.
* If any required information is missing or incorrect during the sign in/sign up process, error messages will pop up on the page.

## 3. Reservation (3 days)
* Logged in users can choose available time slots and make bookings directly from the restaurant page. 
* Logged out users can also look at available times and dates from a restaurant page, but they cannot make a booking.
* Only logged in users can see a list of upcoming and past reservations on their own profile page.

## 5. Create a Restaurant (2 day)
* Logged in users can create a restaurant in their profile
* Logged in owners of restaurants can upload photos and provide menu and popular dishes to be displayed on their restaurant page
* Logged in owners can access calendar and block out dates for booking purposes
* Logged in owners cannot write reviews for their restaurant and delete reviews left by diners

## 4. Review (2 days)
* Logged in users can create, edit, and delete their own reviews.
* Logged in users can choose number of stars to give to a restaurant.
* Logged in and out users can view reviews and ratings left by others on the restaurant page.

## 6. Bookmark a Restaurant (2 days)
* Logged in users can bookmark a restaurant
* Logged in users can see a list of saved restaurants in their profile
* Logged in users can remove restaurants from the saved list in their profile


## 7. Production README (0.5 days)

# Bonus
## Search Bar
* Users can search for restaurants in the search bar by name or cuisine
* Searching by name will return restaurants with either exact or similar names
* Searching by cuisine will return restaurants with matching cuisine hashtag

## Filter reviews
* Users can look through reviews by specifying hashtags
* Users can filter reviews by date and ratings