# MVP List

Welcome to OpenDumpster, an OpenTable clone that will allow users to search for restaurants by name, city and cuisine type, make a reservation, and leave a review on their experience. (Please note that a higher rating means the experience was more dumpster level unlike the actual App). The application will eventually introduce features to allow Restauranteurs to add their new ventures.

## 1. Hosting on Heroku (0.5 days)

## 2. New account creation, login, logout, guest(demo) account (1/7/2019 - 1/8/2019)
* Users can sign up, login, logout through modal
* Certain features are not usable unless logged in
* Setup guest account button for demo purposes

## 3. Search & display restaurants (1/9/2019 - 1/13/2019)

* Users can search restaurants by name, cuisines, cities (login not required), specifying the date, seats required, and time frame
* Index search will return all available restaurants (or those that matches the keyword specified) that has any timeslots available on the specified date. The middle timeslot will correspond to the requested time, the two previous time slots will be for the first two timeslots with available seats prior to the requested time, while the two latter time slots are for the first available after the requested time
* Ensure cities / cuisines with no existing seeded restaurants display search error properly (ie "There are no restaurants currently listed for this category / city, please check back later!")
* Restaurants have individual show page
* Restaurant show pages can search for timeslots available by date, seats, and time for that specific restaurant; if no timeslots are available at all on the date requested, will return message to choose another date.
* Styling / debugging, UX improvements

## 4. Reservations (2 days)

* Users can make reservations based on date, time, party size for specific restaurants by simply clicking on the button with the timeslot after search returns result.
* Users will be redirected to a booking confirmation page, where the data is already rendered, and users can simply call create reservation by clicking the submit button.
* Users must be logged in to make a reservation
* Users can view and update or cancel their existing reservations on the reservation show page.
* Reservation show page will render a time slot search so users can change their reservation, upon selection of timeslot, users will be directed to a confirm update page.
* Only users that are the owner of the reservation can cancel / update. Other users attempting to make changes will be re-directed to a permission denied page instead.
* ***Eventually, the show page will not render for non reservation owners, they will instead be redirected to a permission denied page or the home page.
* Styling / debugging, UX improvements

## 5. Rating/Reviews (2 days)

* Users can rate restaurants that they had previous reservations at
* Users can only rate a restaurant once, but is free to edit their existing rating / reviews.
* Users must be logged in to rate a restaurant
* If there is no current users logged in, the restaurant show page will display either a list of reviews, organized by most recent updated comments (or created), or text declaring that there are no reviews available.
* If a user is logged in, the show page will display the create new review container (if the user has previously dined at the restaurant, and have not yet submitted a review), the user's review (if the user has already submitted a previous review), or the standard list of reviews (if the user have not yet dined at the restaurant, and therefore does not qualify to review).
* Ratings for each category based on scale of 1 to 5
* Average ratings for each restaurant that has reviews are displayed on restaurant show page and restaurant index page
* Styling / debugging, UX improvements

## 6. Favorites

* Users can favorite a restaurant by clicking on some display feature at the top right of the restaurant show page banner
* Users must be logged in to favorite a restaurant
* Users page / profile contains a list of their favorite restaurants for quick navigation
* Styling / debugging, UX improvements

## 7. Production README

* Add bonus features

## BONUS:
#### 1. Add / Update additional information on account page
#### 2. Implement Active storage to allow users to upload restaurant pictures, which will then be rendered in a photos category. Change existing placeholder restaurant icons to restaurant pictures in active storage.
#### 3. Add loading modal for more pleasing load cycle when requests are made.
#### 4. Make a "larger party" private party page similar to OpenTable.
#### 5. Add Google login / Facebook login functionalities.
#### 6. Redesign frontend route for reservations to provide more security (maybe a layer of hashing so that the reservation route cannot be guessed by testing reservation ids).
#### 7. Add filters on restaurant index search, and sorting mechanisms for both index search (by name, price, popularity) as well as reviews (by most recent, most reviews posted etc).
#### 8. Users can create a new restaurant (and become owner of the restaurant)
#### 9. Restaurant owners can update information

