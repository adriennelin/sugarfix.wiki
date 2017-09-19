## React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage` (all other components rendered here)
    + `Footer`

## NavBar
+ `NavBar`
    + `SearchBarContainer` + `SearchBar`
       + State: 
    + `UserButtonContainer` + `UserButton`
       + State: `currentUser`

## Business Index
+ Route: `/#/businesses`
+ `FilterBarContainer` + `FilterBar`
+ `BusinessPageContainer`
  + `BusinessIndexContainer` + `BusinessIndex`
    + Components:
      + `BusinessIndexItem`
         + State: `business[:id]`
  + `GoogleMapContainer`
    + Components:
      + `MapHeader`
        + State: `business[:id]`
      + `Map`
        + State: `business[:id]`

## Business Show
+ Route: `/#/businesses/:businessId`
+ `BusinessContentContainer` + `BusinessContent`
  + Components:
    + `BusinessHeader`
      + State: `business[:id]`
    + `GoogleMap`
      + State: `business[:id]`
    + `BusinessPhotos`
      + State: `business[:id]`
+ `BusinessMainContainer`
  + `ReviewsIndexContainer` + `ReviewsIndex`
    + Components:
      + `ReviewIndexItem`
        + State: `reviews[:id]`
  + `SidebarContainer` + `SideBar`
    + Components:
      + `BusinessSummary` - split into further components
        + State: `business[:id]`

## Review Form
+ Routes: `/#/reviews/new` + `/#/reviews/:reviewId/edit`
+ `ReviewMainContainer`
  + `ReviewFormHeaderContainer` + `ReviewFormHeader`
    + State: `business[:id]`
  + `ReviewFormContainer` + `ReviewForm`
    + State: `reviews[:id]`, `users[:id]`, `ui`, `errors.reviewForm`
+ `PastReviewsSidebarContainer` + `PastReviewsSidebar`
  + Components: `PastReviewItem`
    + State: `business[:id]`

## Session Form
+ Routes: `/#/login` and `/#/signup`
+ `SessionFormContainer` + `SessionForm`
  + State: `loggedIn`, `errors`

