# Store Examples for projects

## AirBnb Store Shape:

```js
store = {
  spots: {
    [spotId]: {
        spotData
    },
   userSpots: {
    [userId]: {
        spotData
    },
    singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
  },

  reviews: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
       },
  },

  session: {
    user: {
      [userId]: {
          userData,
        },
    },
  },

  bookings: {
    user: {
      [bookingId]: {
        bookingData,
        Spot: {
          spotData,
        },
      },
      optionalOrderedList: [],
    },

    spot: {
      [bookingId]: {
        bookingData,
      },
      optionalOrderedList: [],
    },
  },
};
```