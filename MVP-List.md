# MVP List

OpenSpot is a clone of OpenTable, an online restaurant-reservation application that allows users to find dining spots, make reservations, and give ratings and reviews that are viewable by others.

## 1. Hosting on Heroku (1 day)

## 2. Splash/Authentication (3 days)
* Users can view landing page and restaurant pages without logging in, but they cannot make reservations or edit any reviews. 
* Users can create new accounts, log into and out of their existing accounts, and delete an account.
* Users have the option to log in with a demo account and access full functionalities of the site.
* On the signup page, users can provide information for their profile to be saved in the database. They are allowed to make changes to their profile information at any point in the future.
* If any required information is missing or incorrect during the sign in/sign up process, error messages will pop up on the page.

## 3. Reservation (2 days)
* Users can search for a restaurant.
Logged in users can look at available times and dates from a restaurant page and make a booking.
Logged in users can see a list of reservations in their profile page.
Logged in users can see a list of past reservations in their profile page.

## 4. Review (2 days)
Users can "favorite" a restaurant, create, edit, and delete reviews.

Logged in users can follow other users
Users can view who another user is following and who is following that user through links on the profile page
Logged in users have a feed under "home" of recent meows by followed users
Logged out users do not have a home tab on the explore page

## 5. Likes & Replies (1 day)
Logged in users can reply to meows
Replies display on a meow's show page and on a separate tab of the user profile
Logged in users can like meows or replies
Users can view who liked a meow or reply through links on the meow's page

## 6. Search (2 days)
Users can search for other users by their Meower handle or name
Users can search for meows containing the search string
The current string and results for other users display in search suggestions
Clicking a user in search suggestions takes you to that user's profile
Clicking the search string or pressing enter takes you to a search landing page with sections for matching users and meows including that string

## 7. Production README (0.5 days)

# Bonus
## Search by hashtags
Users search by hashtags rather than searching through entire meow text
Meows will be associated with the included hashtags for faster search

## Remeows & 'quote' meows
Users can 'remeow' (retweet) other user's meows
Remixes display on the feed of users following the remixing user, and on the profile page as though it were a normal meows
Remixes indicate that they are remixes and the user that originally posted the meow
Cannot like or reply to specifically a remix
'Quote' meows are similar to remeows but with additional text
'Quote' meows can be interacted with like other meows (like/reply)