# Backend Routes

### HTML
***
* `GET / StaticPagesController#root`


### API Endpoints
***


**users**
* `GET /api/leels/:leel_id/users` shows a list of users who liked that specific leel
* `GET /api/replies/:reply_id/users` shows a list of users who liked that specific reply
* `GET /api/users/:id` shows a single user profile detail
* `POST /api/users` new user sign up
* `PATCH /api/users/:id` edit user
* `GET /api/users/search` shows matching searches for leelers

**session**
* `POST /api/session` log in
* `DELETE /api/session` log out

**leels**
* `GET /api/leels` shows leels feeds
* `GET /api/leels/:id` shows a single leel page
* `POST /api/leels` create new leel
* `PATCH /api/leels/:id` edit a leel
* `DELETE /api/leels/:id` delete a leel
* `GET /api/leels/search` shows matching searches for leels

**replies**
* `GET /api/users/:user_id/replies` shows a user's replies
* `GET /api/replies/:id` shows info on a specific reply
* `POST /api/leels/:leel_id/replies` create a new reply on a leel
* `PATCH /api/replies/:id` edit a specific reply
* `DELETE /api/replies/:id` deletes a reply

**likes**
* `GET /api/users/:user_id/likes` shows leels info and users info who liked the leel
* `POST /api/leels/:leel_id/likes` like a leel
* `POST /api/replies/:reply_id/likes` like a reply
* `DELETE /api/likes/:id` delete a leel

**follows**
* `POST /api/users/:user_id/follows` follow a leeler
* `DELETE /api/follow/:id` unfollow a leeler