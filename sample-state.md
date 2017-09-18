# Sample State

      {
        entities: {
        businesses: {
          1: {
            id: 1,
            name: 'Sinaloa',
            rating: 4.5,
            address: '6432 Folsom, San Francisco, CA',
            phone: '(415) 456-6789',
            type: ['Food Truck', 'Tacos'],
            location: {lat:134.0, lon:-123.23},
            img: "???"
          },
          2: {
            id: 2,
            name: 'Jamba Juice',
            rating: 4.5,
            address: '6456 Folsom, San Francisco, CA',
            phone: '(415) 336-6789',
            type: ['Drinks', 'Stuff'],
            location: {lat:134.0, lon:-123.23},
            img: "???",
            moreInfo: {
              Reservations: false,
              Delivery: false,
              Take_Out: true,
              Credit_Cards: false,
              Apple_Pay: false,
              Android_Pay: false,
              Good_For: ['Lunch', 'Dinner', 'Late Night'],
              Parking: ['Street', 'Private Lot']
              Bike_Parking: true
            }
          },
          3: {
            id: 3,
            name: 'I-Tea',
            rating: 4.5,
            address: '777 Park, Alameda, CA',
            phone: '(510) 533-5957',
            type: ['Boba', 'Taiwanese Drinks'],
            location: {lat:133.0, lon:-123.23},
            img: "???"
          }
        },
        reviews: {
          1: {
            id: 1,
            author_id: 3,
            biz_id: 56,
            body: "The food was absolutely amazing!"
          },
          2: {
            id: 2,
            author_id: 1,
            biz_id: 2,
            body: "Not sure if I'll ever go back."
          }
        },
        users: {
          1: {
            id: 1,
            username: "chewbaccaJerky"
          },
          2: {
            id: 2,
            username: "dianeMariel"
          }
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Invalid Credentials"],
        reviewForm: ["Body cannot be blank."]
      },
      session: {
        currentUser: {
          id: 2,
          username: "dianeMariel",
          img_url: "https://something.com/somePhoto"
        }
      }
    }
