Sample State:
```JS
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'pikachu',
        email: 'pikachu@freepokemon.com',
        firstName: 'Pikachu',
        lastName: 'Ichooseyou',
        phoneNumber: '123-456-7890',
        ownedRestaurant: [3, 7, 20],
        reservations: [8, 99],
        favouriteIds: [1, 2, 3, 4, 5],
        reviewIds: [1, 2, 3, 4, 5]
      },
      23: {
        id: 23,
        username: 'pikachu',
        email: 'pikachu@freepokemon.com',
        firstName: 'Pikachu',
        lastName: 'Ichooseyou',
        phoneNumber: '123-456-7890',
        ownedRestaurantIds: [3, 7, 20],
        reservationsIds: [8, 99],
        favouriteRestaurantsIds: [1, 2, 3, 4, 5],
        reviewsIds: [85]
      },
    // ...more Users
    }
    restaurants: {
      3: {
        id: 3,
        name: 'Tsuta Japanese Soba Noodles',
        address: '155 4th Street',
        cityId: 1,
        phone: '415-757-0092',
        website: 'https://tsutaramenusa.com/',
        cuisineId: [5, 27],
        hours: '
          Sunday 11AM–3PM, 4:30–9PM
          Monday 11AM–3PM, 4:30–9PM
          Tuesday 11AM–3PM, 4:30–10PM
          Wednesday 11AM–3PM, 4:30–9PM
          Thursday 11AM–3PM, 4:30–9PM
          Friday 11AM–3PM, 4:30–10PM
          Saturday 11AM–3PM, 4:30–10PM',
        description: 'A Michelin-starred ramen outfit from Tokyo brings high-minded noodles & sides to buzzy quarters.',
        ownerId: 1,
        reservationsId: [33, 50],
        favoriteDinersId: [],
        reviewsId: [85],
        
      },
      // ...more restaurants
    }
    cuisines: {
      5: {
        id: 5,
        type: 'Japanese',
      },
      27: {
        id: 27,
        type: 'Ramen',
      }
      // ...more cuisines
    },
    cities: {
      1: {
        id: 1,
        name: 'San Francisco',
        countryId: 1
      },
      // ...more cities
    },
    countries: {
      1: {
        id: 1,
        name: 'USA'
      },
    },
    reservations: {
      10: {
        id: 10,
        userId: 12,
        restaurantId: 1,
        startTime: '18:00:00',
        date: '02/01/2018'
        seats: 2,
      }
      // ...more reservations
    }
    favourites: {
      1: {
        id: 1,
        userId: 1,
        restaurantId: 3,
      }
      // ...more favorites
    }
    reviews: {
      85: {
        id: 85,
        userId: 23,
        restaurantId: 3,
        overallRating: 1,
        foodRating: 2,
        serviceRating: 1,
        ambianceRating: 1,
        comment: 'You can see poop overflowing from the kitchen drains into the dining room. The smell was absurd. I don't understand why this place hasn't been shut down by the Health Department already. What kind of a one Michelin star restaurant is this? Everything was too salty, and the side portions are so large, I'm not sure if this is a Ramen restaurant or a fried chicken place. Given the other conditions, can I even trust this meat to be chicken?'
      }
      // ...more reviews
    }
  },

  errors: {
    signup: ["Username has already been taken", "Email has already been taken", "Phone number must be at least 9 digits long"],
    login: ["Invalid credentials"],
    reservations: ["Reservations cannot be made for the past"]
    reviews: ["You have not yet dined at the restaurant, please only provide a review after your reservation"]
  },
  
  session: {
    currentUser: {
      id: 1,
      firstName: "Pikachu",
      email: "pikachu@freepokemon.com",
    }
  }
}

```