```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "John",
        lastName: "Smith",
        email: "johnsmith@gmail.com",
        reservations: [7],
        reviews: [2],
        favorites: [9]
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: "Keens Steakhouse",
        address: "72 W 36th St., New York, NY 10018",
        phoneNumber: 2129473636,
        hours: "Monday - Friday: 11:45am - 10:30pm, Saturday: 5pm - 10:30pm, Sunday: 5pm - 9:30pm",
        priceRange: "$31 to $100",
        cuisine: "Steakhouse",
        description: "Keens has become Manhattan's best known USDA Prime-only steakhouse."
      }
    },
    reservations: {
      1: {
        id: 1,
        userId: 8,
        restaurantId: 5,
        email: "janedoe@gmail.com",
        phoneNumber: 9293695031,
        partySize: 2,
        date: 01-20-2023,
        time: 7:30pm,
        specialRequent: "none"
      }
    },
    reviews: {
      1: {
        id: 1,
        userId: 1,
        restaurantId: 4,
        ratingFood: 5,
        ratingService: 5,
        ratingAmbiance: 5,
        ratingValue: 5,
        noiseLevel: 2,
        ratingOverall: 5,
        body: "Amazing restaurant. Highly recommend.",
      }
    },
    favorites: {
      1: {
        id: 1,
        userId: 2,
        restaurantId: 3
      }
    }
  },
  session: {
    user: {
      id: 1,
      email: "johnsmith@gmail.com"
    }
  },
  errors: {
    login: ["Invalid email/password combination"],
    signup: ["Account with this email already exists", "Password must be longer than 6 characters"] 
  }
}

```