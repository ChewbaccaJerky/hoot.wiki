# Component Hierarchy

## Functional Component Hierarchy
- `Root`
  - `App`
    - `Navbar`
    - `MainPage`
    - `Footer`

## NavBar
- Components:
  - `SessionButtonContainer` + `SessionButton`
    - State: `session`
  - `BusinessSearchBarContainer` + `BusinessSearchBarContainer`
    - State: `businesses`, `users`

## Map
- Components: MapContainer + Map
  - State: `businesses`

## ImageCarousel
- `ImageCarouselContainer` + `ImageCarousel`
  - Route: `/#/biz/:id`
  - State: `businesses[:id]`
  - Component: `ImageCarouselItem`
    - State: `businesses[:id]`
***

## NewBusinesses
- `NewBusinessIndexContainer` + `NewBusinessIndex`
  - Route: `/#/`
  - State: `businesses`, `users`
  - Components: `NewBusinessItem`
    - State: `businesses[:id]`, `users`

## Businesses
- `BusinessShowContainer` + `BusinessShow`
  - Route: `/#/biz/:id`
  - State: `businesses[:id]`, `users`, `reviews`
  - Components: 
    - `BusinessCardContainer` + `BusinessCard`
      - State: `businesses[:id]`
    - `BusinessCurrentInfoContainer` + `BusinessCurrentInfo`
      - State: `businesses[:id]`
    - `BusinessDetailInfo`
      - State: `businesses[:id]`

## BusinessSearch
- `BusinessSearchIndexContainer` + `BusinessSearchIndex`
  - Route: `/#/`
  - State: `ui`
  - Components: `BusinessIndexItem`
    - State: none ( Use Ajax Call )

## Reviews
- `ReviewIndexContainer` + `ReviewIndex`
  - Route: `/#/biz/:id`
  - State: `reviews`
  - Component: `ReviewIndexItem`
    - State: `users[:id]`, `review[:id]`
- `ReviewFormContainer` + `ReviewForm`
  - Route: `/#/biz/:bizId/review/new` + `/biz/:bizId/review/:id/edit`
  - State: `reviews[:id]`

## Sessions
- `SessionFormContainer` + `SessionForm`
  - Route: `/#/login` and `/#/signup`
  - State: `errors.login`

***
