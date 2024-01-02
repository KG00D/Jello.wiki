# API Routes

## Sign Up
* A new user can sign up
  * 'POST api/users'
    * Successful Response (201):
    * ![Screenshot 2023-12-11 at 4 38 31 PM](https://github.com/KG00D/Jello/assets/117706901/a5cb119a-f566-4717-8839-ab77ffe84944)
    * Error Response - Body Validation Errors (404):
    * ![Screenshot 2023-12-11 at 4 41 42 PM](https://github.com/KG00D/Jello/assets/117706901/10203d57-44db-415b-acd8-41bcb84f1a42)
    * Error Response - Invalid Username or Email (500):
    * ![Screenshot 2023-12-11 at 4 42 49 PM](https://github.com/KG00D/Jello/assets/117706901/be7d0690-3e1a-4f6c-bff7-bab67f95824e)

## Log In
* An existing user can log in
  * 'POST api/session'
    * Successful Response (200):
    * ![Screenshot 2023-12-11 at 4 44 46 PM](https://github.com/KG00D/Jello/assets/117706901/820d501d-bd6b-4e1b-a89f-b1d4755d6bb8)
    * Error Response - Invalid Credentials (401):
    * ![Screenshot 2023-12-11 at 4 45 44 PM](https://github.com/KG00D/Jello/assets/117706901/9b272a86-c0ba-4178-96d8-c5bd4724d2dd)

## Get Current User
* Get the current user
  * 'GET api/session'
    * Successful Response - Logged In User (200):
    * ![Screenshot 2023-12-11 at 4 49 03 PM](https://github.com/KG00D/Jello/assets/117706901/ad06613d-11e9-455d-90d2-aa83f7b5c8f7)
    * Successful Response - No Logged In User (200):
    * ![Screenshot 2023-12-11 at 4 50 04 PM](https://github.com/KG00D/Jello/assets/117706901/b937cd75-d37d-4e71-8321-d1724c4dace6)

## Get All Users
* Get all users
  * 'GET api/users'
    * Successful Response (200):
    * ![Screenshot 2023-12-11 at 5 10 51 PM](https://github.com/KG00D/Jello/assets/117706901/022994a2-32fa-4fc5-bb23-610ddcadcee9)


## Boards
* A logged in user can view all of their boards
  * `GET api/boards`
    * Successful Response (200): 
    * ![Screenshot 2023-12-11 at 4 26 35 PM](https://github.com/KG00D/Jello/assets/117706901/9960ad37-3441-464a-8dad-9894fc738c31)

* A logged in user can view all boards shared with them
  * `GET api/boards/:userId`
    * Successful Response (200):
    * ![Screenshot 2023-12-11 at 4 26 35 PM](https://github.com/KG00D/Jello/assets/117706901/9960ad37-3441-464a-8dad-9894fc738c31)
* A logged in user can view an individual board
  * `GET api/boards/:id`
    * Successful Response (200):
    * ![Screenshot 2023-12-11 at 4 28 33 PM](https://github.com/KG00D/Jello/assets/117706901/64583106-1ecd-47f0-8b1a-b5139c31e060)
    * Error Response (403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="369" alt="Screenshot 2023-12-07 at 8 17 43 PM" src="https://github.com/KG00D/Jello/assets/117706901/f94943d1-e24e-4f00-a216-5258cbef7e5c">
* A logged in user can create a board
  * `POST api/boards`
    * Successful Response (201):
    * ![Screenshot 2023-12-11 at 4 29 20 PM](https://github.com/KG00D/Jello/assets/117706901/2dd2cd44-4eb1-4edc-9721-a316ea075aa8)
    * Error Response - Body Validation Errors (404):
    * <img width="551" alt="Screenshot 2023-12-07 at 7 59 27 PM" src="https://github.com/KG00D/Jello/assets/117706901/f6d996e8-c17e-4c6f-ab72-e776add1aad9">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
* A logged in user can edit their board
  * `PUT api/boards/:id`
    * Successful Response (200):
    * ![Screenshot 2023-12-11 at 4 29 20 PM](https://github.com/KG00D/Jello/assets/117706901/2dd2cd44-4eb1-4edc-9721-a316ea075aa8)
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
    * ![Screenshot 2023-12-11 at 4 30 12 PM](https://github.com/KG00D/Jello/assets/117706901/2cc729f9-94c3-49a7-b905-bee0d205aa4b)
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="369" alt="Screenshot 2023-12-07 at 8 17 43 PM" src="https://github.com/KG00D/Jello/assets/117706901/f94943d1-e24e-4f00-a216-5258cbef7e5c">
* A logged in user can create a list for an associated board
  * `POST api/boards/:id/lists`
    * Successful Response (200):
    * ![Screenshot 2023-12-11 at 4 31 05 PM](https://github.com/KG00D/Jello/assets/117706901/e97ec1e9-3e21-48fb-a1ef-c67cd5ed1624)
    * Error Response - Body Validation Errors (400):
    * <img width="360" alt="Screenshot 2023-12-07 at 8 02 46 PM" src="https://github.com/KG00D/Jello/assets/117706901/dfa4f454-ac91-47b2-a936-3b3dcc894778">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="369" alt="Screenshot 2023-12-07 at 8 17 43 PM" src="https://github.com/KG00D/Jello/assets/117706901/f94943d1-e24e-4f00-a216-5258cbef7e5c">
* A logged in user can edit a list for an associated board
  * `PUT api/lists/:id`
    * Successful Response (200):
   * ![Screenshot 2023-12-11 at 4 31 05 PM](https://github.com/KG00D/Jello/assets/117706901/e97ec1e9-3e21-48fb-a1ef-c67cd5ed1624)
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
    * <img width="549" alt="Screenshot 2024-01-02 at 3 29 39 PM" src="https://github.com/KG00D/Jello/assets/117706901/ae4c8fd4-8d35-4e91-beef-995fe1eb7bef">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="366" alt="Screenshot 2023-12-07 at 8 20 15 PM" src="https://github.com/KG00D/Jello/assets/117706901/99f2c3fb-339f-44c6-a16a-2f7370526dae">
* A logged in user can create a card associated with a list and board
  * `POST api/lists/:id/cards`
    * Successful Response (200):
    * <img width="523" alt="Screenshot 2024-01-02 at 3 30 10 PM" src="https://github.com/KG00D/Jello/assets/117706901/8636e44a-8cf7-4743-aa3d-b61799ab903b">
    * Error Response - Body Validation Errors (400):
    * <img width="342" alt="Screenshot 2024-01-02 at 3 30 44 PM" src="https://github.com/KG00D/Jello/assets/117706901/fdf0a5ed-878f-4016-a275-c7aea4673128">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="366" alt="Screenshot 2023-12-07 at 8 20 15 PM" src="https://github.com/KG00D/Jello/assets/117706901/99f2c3fb-339f-44c6-a16a-2f7370526dae">
* A logged in user can update a card associated with a list and board
  * `PUT api/cards/:id`
    * Successful Response (200):
    * ![Screenshot 2023-12-11 at 4 32 36 PM](https://github.com/KG00D/Jello/assets/117706901/d7243ced-e236-4d4e-a12a-da43311163ec)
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
    * ![Screenshot 2023-12-11 at 4 33 39 PM](https://github.com/KG00D/Jello/assets/117706901/cc58038c-aa0a-45d3-a349-8d6877036100)
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="346" alt="Screenshot 2023-12-07 at 8 21 34 PM" src="https://github.com/KG00D/Jello/assets/117706901/39ec876e-f1d1-4076-ad46-e6619d65a9b0">
* A logged in user can create comments on a card
  * `POST api/cards/:id/comments`
    * Successful Response (200):
    * ![Screenshot 2023-12-11 at 4 34 02 PM](https://github.com/KG00D/Jello/assets/117706901/e49c73b9-e0d2-46e8-a361-1470c6b2cff3)
    * Error Response - Body Validation Errors (400):
    * <img width="491" alt="Screenshot 2023-12-07 at 8 11 41 PM" src="https://github.com/KG00D/Jello/assets/117706901/c8685be8-d0ef-4321-9847-90459603d696">
    * Error Response - Unauthorized(403):
    * <img width="271" alt="Screenshot 2023-12-07 at 7 52 40 PM" src="https://github.com/KG00D/Jello/assets/117706901/d9ee647c-d577-4375-b243-26d5b3220d98">
    * Error Response (404):
    * <img width="346" alt="Screenshot 2023-12-07 at 8 21 34 PM" src="https://github.com/KG00D/Jello/assets/117706901/39ec876e-f1d1-4076-ad46-e6619d65a9b0">
* A logged in user can update comments on a card
  * `PUT api/comments/:id`
    * Successful Response (200):
    * ![Screenshot 2023-12-11 at 4 34 02 PM](https://github.com/KG00D/Jello/assets/117706901/e49c73b9-e0d2-46e8-a361-1470c6b2cff3)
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


