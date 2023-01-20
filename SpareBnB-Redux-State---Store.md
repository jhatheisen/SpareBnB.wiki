## SpareBnB Store Shape:

```js
store/state = {
  session : {
    user: {
      userData
    }
  },
  spots: {
    page: numOfPagesOfSpotsLoaded,
    size: sizeOfQueryForLoadingSpots,
    Spots: [
      arrayOfManySpots
    ],
    detailSpot: {
      oneSpotData,
      Owner: {
        ownerData
      },
      SpotImages: {
        spotImagesData
      }
    }
  },
  reviews: {
    Reviews: [
      array,
      of,
      reviews
    ]
  },
  bookings: {
    Bookings: [
      array,
      of,
      bookings
    ]
  },
  maps: {
    key: 'googleMapsKeyString'
  }
}

```