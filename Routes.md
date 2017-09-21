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
+ `GET /api/businesses` - returns businesses by search filters
+ `GET /api/businesses/:id` - returns business with :id
+ `POST /api/businesses` - create new business
+ `PATCH /api/businesses/:id` - edit business

### `reviews`
+ `GET /api/reviews`
+ `POST /api/reviews` - create new review
+ `PATCH /api/reviews/:id` - edit review
+ `DELETE /api/reviews/:id` - delete review

### `photos`
+ `GET /api/photos` - returns photos (filtered by `biz_id`)
+ `POST /api/photos` - add photo to current business page
+ `DELETE /api/photos/:photoId` - delete photo

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `users`
+ `POST /api/user` - sign up