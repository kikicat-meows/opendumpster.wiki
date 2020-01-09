# MVP List

Welcome to OpenDumpster, an OpenTable clone that will allow users to search for restaurants by name, city and cuisine type, make a reservation, and leave a review on their experience. (Please note that a higher rating means the experience was more dumpster level unlike the actual App). The application will eventually introduce features to allow Restauranteurs to add their new ventures.

## 1. Hosting on Heroku (0.5 days)

## 2. New account creation, login, logout, guest(demo) account (1/7/2019 - 1/8/2019)
* Users can sign up, login, logout
* Certain features are not usable unless logged in
* Setup guest account button for demo purposes

## 3. Search restaurants (1/9/2019 - 1/13/2019)

* Setup state to allow users to switch their default cities; on the homepage, it'll simply update the display text, but on the search result pages it'll dispatch a new search to fetch the restaurants in the new city.
* Users can search restaurants by name, cuisines, cities (login not required)
* Ensure cities / cuisines with no existing seeded restaurants display search error properly (ie "There are no restaurants currently listed for this category / city, please check back later!")
* Restaurants have individual show page
* Styling / debugging, UX improvements

## 4. Rating/Reviews (2 days)

* Users can rate restaurants that they had previous reservations at
* Users must be logged in to rate a restaurant
* Ratings for each category based on scale of 1 to 5
* Average ratings for each restaurant that has reviews are displayed on restaurant show page
* Styling / debugging, UX improvements

## 5. Reservations (2 days)

* Users can make reservations based on date, time, party size for specific restaurants
* Users must be logged in to make a reservation
* Users can view and update or cancel their existing reservations (Update on User Page?)
* Styling / debugging, UX improvements

## 6. Favorites

* Users can favorite a restaurant by clicking on some display feature at the top right of the restaurant show page banner
* Users must be logged in to favorite a restaurant
* Users page / profile contains a list of their favorite restaurants for quick navigation
* Styling / debugging, UX improvements

## 7. Production README

* Add bonus features

## BONUS:
#### 1. Users can create a new restaurant (and become owner of the restaurant)
#### 2. Restaurant owners can update information
#### 3. Users can add additional information on their profile page (add phone, address columns)
#### 4. Refactor SCSS code according to DRY principles

