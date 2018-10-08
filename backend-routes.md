# Backend Routes

## HTML
-`GET /` `StaticPagesController#root`

## API Endpoints
### `Users`
    - `POST /api/users` - SignUp
    - `POST /api/session` - SignIn
        - render show
    - `DELETE /api/session` - Logout
    - `PATCH /api/users` Update - password, email, Host_description
        - render show
    - `GET /api/users/:userId`
        - Res: {id, username}

### `Homes`
    - `POST /api/homes` - 'List a new home'
        - Fields: address, house detail (beds, baths, bedrooms)
          house amenities (internet, washer, dryer)
        - On creation of new home, create new hosting
    - `PATCH /api/homes/:homeId` - update
        - Fields: address, house detail (beds, baths, bedrooms),
          house amenities (internet, washer, dryer)
    - `DELETE /api/homes/:homeId` - delete
        - removes home AND hosting
    - `GET /api/homes/:homeId` - show
        - Fields: address, house detail (beds, baths, bedrooms),
          house amenities (internet, washer, dryer)

### `Hostings`
    - `GET /api/hostings/:userId/host' - get all homes listed by user

### `Bookings`

    - `POST /api/bookings` - create
        - start_booking, end_booking
    - `PATCH /api/bookings/:bookingId` - update
        - Fields: start_booking, end_booking
    - `DELETE /api/bookings/:bookingId` - delete
        - Cancel booking (Only before ending date)

### `Reviews`
    - `POST /api/reviews` - create
        - title, body, homeId
    - `GET /api/reviews/:userId` - show all reviews for userId
    - `DELETE /api/reviews/:reviewId` - delete review

### `Favorites`
    - `POST /api/likes` - create
    - `DELETE /api/likes/:likeId` - delete


## BONUS:

### `Conversation`
    - `POST /api/converstaion` - create

### `Messages`
    - `POST /api/messages` - create
        - conversation Id, body
    - `DELETE /api/messages` - delete

Collections (Favorites)
    - TBD
