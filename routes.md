# API Endpoints

## users
- `POST api/users` - Creates a new user/ Sign Up

## session
- `POST api/session` - Create a new session/ Log In
- `DELETE api/session` - Destroy a session/ Log out

## businesses
- `GET api/businesses` - Returns all businesses filtered by `data: {params}`
- `GET api/businesses/:id` - Returns a business

## search
- `GET api/search/:searchParams` - Search business with searchParams through Google Places API.

## reviews
- `GET api/businesses/:bizId/reviews` - Returns all reviews for the business
- `POST api/businesses/:bizId/reviews` - Create a review
- `GET api/reviews/:id` - Return a review
- `GET api/reviews` - Returns all reviews
- `PATCH api/reviews/:id` - Update a review
- `DELETE api/reviews/:id` - Delete a review

***

# Frontend Routes
- `/` - Home Page
- `/login`
- `/signup`
- `/biz/:id` - Business Show Page
- `/biz/:bizId/review/new` - Create new review
- `/reviews/:id/edit` - Edit existing review
- `/search/:searchParams` - Search Businesses Index with params as a filter