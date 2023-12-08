# API Routes

## Boards
* A logged in user can view all of their boards
  * `GET api/boards`
    * Successful Response (200): 
    * <img width="443" alt="Screenshot 2023-12-07 at 7 27 05 PM" src="https://github.com/KG00D/Jello/assets/117706901/f932d11c-1c2a-462f-bbfe-f1f921594892">
* A logged in user can view all boards shared with them
  * `GET api/boards/:userId`
    * Successful Response (200):
    * <img width="443" alt="Screenshot 2023-12-07 at 7 27 05 PM" src="https://github.com/KG00D/Jello/assets/117706901/f932d11c-1c2a-462f-bbfe-f1f921594892">
* A logged in user can view an individual board
  * `GET api/boards/:id`
    * Successful Response (200):
    * <img width="649" alt="Screenshot 2023-12-07 at 7 31 47 PM" src="https://github.com/KG00D/Jello/assets/117706901/d03e67e2-9c90-4497-8eee-6b717d0a4a5c">
    * Error Response (403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="369" alt="Screenshot 2023-12-07 at 8 17 43 PM" src="https://github.com/KG00D/Jello/assets/117706901/f94943d1-e24e-4f00-a216-5258cbef7e5c">
* A logged in user can create a board
  * `POST api/boards`
    * Successful Response (201):
    * <img width="395" alt="Screenshot 2023-12-07 at 7 32 49 PM" src="https://github.com/KG00D/Jello/assets/117706901/6e4be708-7c23-4478-8e1e-947073856b79">
    * Error Response - Body Validation Errors (404):
    * <img width="551" alt="Screenshot 2023-12-07 at 7 59 27 PM" src="https://github.com/KG00D/Jello/assets/117706901/f6d996e8-c17e-4c6f-ab72-e776add1aad9">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
* A logged in user can edit their board
  * `PUT api/boards/:id`
    * Successful Response (200):
    * <img width="395" alt="Screenshot 2023-12-07 at 7 32 49 PM" src="https://github.com/KG00D/Jello/assets/117706901/6e4be708-7c23-4478-8e1e-947073856b79">
    *Error Response - Body Validation Errors (404):
    * <img width="395" alt="Screenshot 2023-12-07 at 7 32 49 PM" src="https://github.com/KG00D/Jello/assets/117706901/6e4be708-7c23-4478-8e1e-947073856b79">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="369" alt="Screenshot 2023-12-07 at 8 17 43 PM" src="https://github.com/KG00D/Jello/assets/117706901/f94943d1-e24e-4f00-a216-5258cbef7e5c">
* A logged in user can delete their board
  * `DELETE api/boards/:id`
    * Successful Response (200):
    * <img width="362" alt="Screenshot 2023-12-07 at 7 33 56 PM" src="https://github.com/KG00D/Jello/assets/117706901/b025e4c1-21e1-4d05-a984-ceea1353b9ec">
    * Error Response (403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="369" alt="Screenshot 2023-12-07 at 8 17 43 PM" src="https://github.com/KG00D/Jello/assets/117706901/f94943d1-e24e-4f00-a216-5258cbef7e5c">


## Lists
* A logged in user can view lists for each associated board
  * `GET api/boards/:id/lists`
    * Successful Response (200):
    * <img width="687" alt="Screenshot 2023-12-07 at 7 35 48 PM" src="https://github.com/KG00D/Jello/assets/117706901/574664b2-6805-4ed6-8721-5e675af8e58c">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="369" alt="Screenshot 2023-12-07 at 8 17 43 PM" src="https://github.com/KG00D/Jello/assets/117706901/f94943d1-e24e-4f00-a216-5258cbef7e5c">
* A logged in user can create a list for an associated board
  * `POST api/boards/:id/lists`
    * Successful Response (200):
    * <img width="486" alt="Screenshot 2023-12-07 at 7 37 51 PM" src="https://github.com/KG00D/Jello/assets/117706901/6de2065d-d68f-40ba-a24e-3d4904d58f4c">
    * Error Response - Body Validation Errors (400):
    * <img width="360" alt="Screenshot 2023-12-07 at 8 02 46 PM" src="https://github.com/KG00D/Jello/assets/117706901/dfa4f454-ac91-47b2-a936-3b3dcc894778">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="369" alt="Screenshot 2023-12-07 at 8 17 43 PM" src="https://github.com/KG00D/Jello/assets/117706901/f94943d1-e24e-4f00-a216-5258cbef7e5c">
* A logged in user can edit a list for an associated board
  * `PUT api/lists/:id`
    * Successful Response (200):
    * <img width="486" alt="Screenshot 2023-12-07 at 7 37 51 PM" src="https://github.com/KG00D/Jello/assets/117706901/6de2065d-d68f-40ba-a24e-3d4904d58f4c">
    * Error Response - Body Validation Errors (400):
    * <img width="360" alt="Screenshot 2023-12-07 at 8 02 46 PM" src="https://github.com/KG00D/Jello/assets/117706901/dfa4f454-ac91-47b2-a936-3b3dcc894778">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="366" alt="Screenshot 2023-12-07 at 8 20 15 PM" src="https://github.com/KG00D/Jello/assets/117706901/99f2c3fb-339f-44c6-a16a-2f7370526dae">
* A logged in user can delete a list for an associated board
  * `DELETE api/lists/:id`
    * Successful Response (200):
    * <img width="362" alt="Screenshot 2023-12-07 at 7 33 56 PM" src="https://github.com/KG00D/Jello/assets/117706901/b025e4c1-21e1-4d05-a984-ceea1353b9ec">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="366" alt="Screenshot 2023-12-07 at 8 20 15 PM" src="https://github.com/KG00D/Jello/assets/117706901/99f2c3fb-339f-44c6-a16a-2f7370526dae">

## Cards
* A logged in user can view all cards on a board/list
  * `GET api/lists/:id/cards`
    * Successful Response (200):
    * <img width="547" alt="Screenshot 2023-12-07 at 7 39 51 PM" src="https://github.com/KG00D/Jello/assets/117706901/cb954612-c438-4549-a851-4b514925efee">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="366" alt="Screenshot 2023-12-07 at 8 20 15 PM" src="https://github.com/KG00D/Jello/assets/117706901/99f2c3fb-339f-44c6-a16a-2f7370526dae">
* A logged in user can create a card associated with a list and board
  * `POST api/lists/:id/cards`
    * Successful Response (200):
    * <img width="484" alt="Screenshot 2023-12-07 at 7 41 02 PM" src="https://github.com/KG00D/Jello/assets/117706901/1b1646a0-85a9-41fc-9abb-e84b83598935">
    * Error Response - Body Validation Errors (400):
    * <img width="391" alt="Screenshot 2023-12-07 at 8 07 17 PM" src="https://github.com/KG00D/Jello/assets/117706901/03ee74ca-0ef4-4a0d-ab6e-22a1e6c788c2">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="366" alt="Screenshot 2023-12-07 at 8 20 15 PM" src="https://github.com/KG00D/Jello/assets/117706901/99f2c3fb-339f-44c6-a16a-2f7370526dae">
* A logged in user can update a card associated with a list and board
  * `PUT api/cards/:id`
    * Successful Response (200):
    * <img width="484" alt="Screenshot 2023-12-07 at 7 41 02 PM" src="https://github.com/KG00D/Jello/assets/117706901/1b1646a0-85a9-41fc-9abb-e84b83598935">
    * Error Response - Body Validation Errors (400):
    * <img width="391" alt="Screenshot 2023-12-07 at 8 07 17 PM" src="https://github.com/KG00D/Jello/assets/117706901/03ee74ca-0ef4-4a0d-ab6e-22a1e6c788c2">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="346" alt="Screenshot 2023-12-07 at 8 21 34 PM" src="https://github.com/KG00D/Jello/assets/117706901/39ec876e-f1d1-4076-ad46-e6619d65a9b0">
* A logged in user can delete a card associated with a list and board
  * `DELETE api/cards/:id`
    * Successful Response (200):
    * <img width="362" alt="Screenshot 2023-12-07 at 7 33 56 PM" src="https://github.com/KG00D/Jello/assets/117706901/b025e4c1-21e1-4d05-a984-ceea1353b9ec">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="346" alt="Screenshot 2023-12-07 at 8 21 34 PM" src="https://github.com/KG00D/Jello/assets/117706901/39ec876e-f1d1-4076-ad46-e6619d65a9b0">

## Comments
* A logged in user can view all comments on a card
  * `GET api/cards/:id/comments`
    * Successful Response (200):
    * <img width="452" alt="Screenshot 2023-12-07 at 7 43 16 PM" src="https://github.com/KG00D/Jello/assets/117706901/ec9c10e7-6ed5-4b33-9bfe-c8aacc0b6905">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="346" alt="Screenshot 2023-12-07 at 8 21 34 PM" src="https://github.com/KG00D/Jello/assets/117706901/39ec876e-f1d1-4076-ad46-e6619d65a9b0">
* A logged in user can create comments on a card
  * `POST api/cards/:id/comments`
    * Successful Response (200):
    * <img width="350" alt="Screenshot 2023-12-07 at 7 43 54 PM" src="https://github.com/KG00D/Jello/assets/117706901/a695c2be-03ac-42bd-8a2e-6f70b223f662">
    * Error Response - Body Validation Errors (400):
    * <img width="491" alt="Screenshot 2023-12-07 at 8 11 41 PM" src="https://github.com/KG00D/Jello/assets/117706901/c8685be8-d0ef-4321-9847-90459603d696">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="346" alt="Screenshot 2023-12-07 at 8 21 34 PM" src="https://github.com/KG00D/Jello/assets/117706901/39ec876e-f1d1-4076-ad46-e6619d65a9b0">
* A logged in user can update comments on a card
  * `PUT api/comments/:id`
    * Successful Response (200):
    * <img width="350" alt="Screenshot 2023-12-07 at 7 43 54 PM" src="https://github.com/KG00D/Jello/assets/117706901/a695c2be-03ac-42bd-8a2e-6f70b223f662">
    * Error Response - Body Validation Errors (400):
    * <img width="491" alt="Screenshot 2023-12-07 at 8 11 41 PM" src="https://github.com/KG00D/Jello/assets/117706901/c8685be8-d0ef-4321-9847-90459603d696">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="389" alt="Screenshot 2023-12-07 at 8 22 46 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9abb3f9-d245-4701-a308-31be8b83c1f3">
* A logged in user can delete comments on a card
  * `DELETE api/comments/:id`
    * Successful Response (200):
    * <img width="362" alt="Screenshot 2023-12-07 at 7 33 56 PM" src="https://github.com/KG00D/Jello/assets/117706901/b025e4c1-21e1-4d05-a984-ceea1353b9ec">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="389" alt="Screenshot 2023-12-07 at 8 22 46 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9abb3f9-d245-4701-a308-31be8b83c1f3">


