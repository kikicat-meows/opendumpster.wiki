## Base Structure
* **`Root`**
    * **`App`**
        * **`NavBar`**
        * **`Main`**: react components go here
        * **`Footer`**

## Dynamic React Components
* `/` : Splash & Random Restaurants in Carousel format
* `/login` : SessionForm, default Protected Pages redirects here
* `/signup` : NewUserForm
* `/search` : SearchBar, Filters, Search Results (General Search)
* `/cuisines/:cuisineId` : List Restaurants by Cuisines
* `/cities/:cityId` : List Restaurants by Cities
* `/restaurants/:restaurantId` : Restaurant Show Page
* `/reservations/` : Reservation Index
* `/reservations/:reservationsId/edit` : Reservation Edit Form
* `/:userId/` : User Profile, Reservation History, Link to Favorite Restaurants
* `/:userId/favorites` : CurrentUser's Favorite Restaurants
