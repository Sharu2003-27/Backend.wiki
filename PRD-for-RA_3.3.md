# PRD for RA_3.3

* Installed react-router-dom for routing.
* Created Nav component for navigation between Report and Pending pages.
* Defined ReviewContext for global state sharing.
* Wrapped App with ReviewContext.Provider to pass reviewItems.
* Created initialReviewItems array (URL + isReviewed).
* Implemented useState for managing reviewItems.
* Added toggleReviewItem(url) to update isReviewed status.
* Displayed repositories in list with conditional styling (line-through when reviewed).
* Shown reviewed count using .filter() inside App.
* Used reviewItems.map() instead of initialReviewItems.map() to reflect state updates.
* Passed reviewItems (not misleading initialItems) in context provider.
* In Nav, used context to display Pending (unreviewed / total) count.
* Fixed typo isReviewd → isReviewed.
* Configured BrowserRouter with two routes: / → Reporting, /pending → Pending.
* Added key prop to <li> for proper React list rendering.
* Maintained separation of concerns (App = State + Routing, Nav = Navigation, Context = Global state).
* Ensured immutability while updating state (.map() usage).