## Frontend Routes
+ `/login`
+ `/signup`
+ `/` - business index, map
+ `/businesses/:businessId` - business page (details & review index)
+ `/businesses/:businessId/newreview`- create new review from business page
+ `/reviews/:reviewId/edit` - edit review
+ `/user/:userId` - user profile (bonus MVP)

## API Endpoints
### `businesses`
+ `GET /api/businesses` - returns all businesses
+ `GET /api/businesses/:id` - returns business with :id
+ `POST /api/businesses` - create new business
+ `PATCH /api/businesses/:id` - edit business

### `reviews`
+ `GET /api/reviews`
+ `POST /api/reviews` - create new review
+ `PATCH /api/reviews/:id` - edit review
+ `DELETE /api/reviews/:id` - delete review

### `search`
+ `GET /api/omnisearch` - search businesses and reviews

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `users`
+ `POST /api/user` - sign up