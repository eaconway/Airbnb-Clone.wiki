# FrontEnd Routes

Top-Level Components
- Root
    - App
        - Header and NavBar
        - Main Component
        - Footer

- Header and Navbar (ROUTE) - Path: `/`
    - Logo - Link to= `/`
    - Search bar - Submit => Path: `/search/:searchId`
    - Nav
        - Become a host - Link to=`/newhome`
        - Saved - Link to=`/users/:userId/favorites`
        - Trips - Link to=`/users/:userId/trips`
        - Messages - Link to=`/messages`
        - Help - Link to=`/help`
        - ProfileImg - Link to=`/user/:userId/profile`

Routes within App, in Main Component above, will render components between navbar and footer
<Switch Routes>

- Main Content (ROUTE) - Path: `/`
    - Recommendations (ROUTE) - Path: `/` (PROTECTED PATH)
        - homes - Path: `/homes`
        - experiences - Path: `/experiences`
        - restaurants - Path: '/restaurants'
    - Continue Search (ROUTE) - PATH: '/' (PROTECTED PATH)
        - Previous Search - Path: '/users/:userId/latestSearch'
    - AirbnAnime Plus - PATH: '/homes/:id'
    - Recommended for you (cities) - PATH: '/' (PROTECTED PATH)
        - Konoha - PATH: '/search/:searchId'
        - Whole Cake Island - PATH: '/search/:searchId'
        - Saboady - PATH: '/search/:searchId'

- Search Content (ROUTE) - Path: '/search'
    - Filters - PATH: '/search/:searchId'
    - Results
        - Home #1 - Path: 'homes/:homeId'
        - Home #2 - Path: 'homes/:homeId'
        - Home #3 - Path: 'homes/:homeId'

- Homes Content (ROUTE) - Path: '/homes'
    - Bookings bar - PATH: '/bookings/:homeId'
    - Image Gallery - PATH: '/homes/:homeId/images'
    - Contact Host - PATH: '/messages/:hostId'
    - Reviews
    - Host Profile - PATH: '/users/:hostId'

- Bookings Content (ROUTE) - Path: '/bookings' (PROTECTED PATH)
    - Bookings form - PATH: '/bookings'

#Bonus

- User Profiles (ROUTE) - Path: '/users/:hostId'

- Messages (ROUTE) - Path: '/messages'
