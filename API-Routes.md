# API Routes

## Boards
* A logged in user can view all of their boards
* * `GET api/boards`
* A logged in user can view all boards shared with them
* * `GET api/boards/:userId`
* A logged in user can view an individual board
* * `GET api/boards/:id`
* A logged in user can create a board
* * `POST api/boards`
* A logged in user can edit their board
* * `PUT api/boards/:id`
* A logged in user can delete their board
* * `DELETE api/boards/:id`

## Lists
* A logged in user can view lists for each associated board
* * `GET api/boards/:id/lists`
* A logged in user can create a list for an associated board
* * `POST api/boards/:id/lists`
* A logged in user can edit a list for an associated board
* * `PUT api/lists/:id`
* A logged in user can delete a list for an associated board
* * `DELETE api/lists/:id`

## Cards
* A logged in user can view all cards on a board/list
* * `GET api/lists/:id/cards`
* A logged in user can create a card associated with a list and board
* * `POST api/lists/:id/cards`
* A logged in user can update a card associated with a list and board
* * `PUT api/cards/:id`
* A logged in user can delete a card associated with a list and board
* * `DELETE api/cards/:id`

## Comments
* A logged in user can view all comments on a card
* * `GET api/cards/:id/comments`
* A logged in user can create comments on a card
* * `POST api/cards/:id/comments`
* A logged in user can update comments on a card
* * `PUT api/comments/:id`
* A logged in user can delete comments on a card
* * `DELETE api/comments/:id`
