## React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `HeaderContainer`
      + `SearchBar`
      + `NavBar`
    + `MainBody` (all other components rendered here)
    + `Footer`

## Browse Businesses, Filters
+ `FilterContainer`
  + `FilterBar`
+ `BusinessPageContainer`
  + `BusinessIndexContainer`
    + `BusinessIndex`
      + `BusinessIndexItem`
  + `GoogleMapContainer`
    + `MapHeader`
    + `Map`

## Business Show
+ `BusinessContentContainer`
  + `BusinessHeader`
  + `GoogleMap`
  + `BusinessPhotos`
+ `BusinessMainContainer`
  + `ReviewsIndexContainer`
    + `ReviewsIndex`
    + `ReviewIndexItem`
  + `SidebarContainer`
    + `BusinessSummary`

## Session Form
+ `SessionFormContainer`
  + `SessionForm`
