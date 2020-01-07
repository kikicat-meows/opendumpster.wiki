# MVP List

OpenTable Clone is an application that allows users to setup restaurants, make reservations, and provide reviews on their dining experience after their reservations.

## 1. Hosting on Heroku

## 2. New account creation, login, logout, guest(demo) account
* Users can sign up, login, logout
* Certain features are not usable unless logged in
* Setup guest account button for demo purposes

## 3. Create and search restaurants
* Users can create a new restaurant (and become owner of the restaurant)
* Users can search restaurants by name, cuisines, cities (login not required)
* Ensure cities / cuisines with no existing seeded restaurants display search error properly (ie "There are no restaurants currently listed for this category / city, please check back later!")
* Restaurants have individual show page
* Restaurant owners can update information
* Styling / debugging, UX improvements

## 4. Reservations
* Users can make reservations based on date, time, party size for specific restaurants
* Users must be logged in to make a reservation
* Users can view and update or cancel their existing reservations (Update on User Page?)
* Styling / debugging, UX improvements

## 5. Rating/Reviews
* Users can rate restaurants that they had previous reservations at
* Users must be logged in to rate a restaurant
* Ratings for each category based on scale of 1 to 5
* Average ratings for each restaurant that has reviews are displayed on restaurant show page
* Styling / debugging, UX improvements

## 6. Favorites
* Users can favorite a restaurant by clicking on some display feature at the top right of the restaurant show page banner
* Users must be logged in to favorite a restaurant
* Users page / profile contains a list of their favorite restaurants for quick navigation
* Styling / debugging, UX improvements

## 7. Production README
* Add bonus features
* Refactor reservations to specify timeslot capacity, so that when new reservations are made time slots that are full will not be displayed