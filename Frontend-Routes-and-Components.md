### Frontend Routes and Components

* Root
   * App
      * Topbar
         * Search
         * CurrentUser
      * Main Component
      * Right bar
         * Follow Recommendations

### If not logged in:
* /
   * Scroll Content
      * Login Header
* /login
    * Login Form

### Either:
* /search
   * SearchBar
   * ResultsTab
      * People
         * UserIndexItem
      * leelsIndex
         * leelIndexItem
* /users/:userId
   * ProfileBanner
   * Userbar
* /leels/:leelId
   * leelDetails
   * ReliesIndex
* /replies/:replyId
   * likeIndex
   * ReplyDetails

### If logged in
* / (exact)
   * Redirect to /home
* /home
   * leelform
      * leelsIndex
         * leelIndexItem

### Medals:
* signup
* leels
* replies
* profile





