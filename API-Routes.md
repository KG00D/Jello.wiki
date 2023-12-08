# API Routes

## Boards
* A logged in user can view all of their boards
* * `GET api/boards`
* * * <img width="443" alt="Screenshot 2023-12-07 at 7 27 05 PM" src="https://github.com/KG00D/Jello/assets/117706901/f932d11c-1c2a-462f-bbfe-f1f921594892">
* A logged in user can view all boards shared with them
* * `GET api/boards/:userId`
* * * <img width="443" alt="Screenshot 2023-12-07 at 7 27 05 PM" src="https://github.com/KG00D/Jello/assets/117706901/f932d11c-1c2a-462f-bbfe-f1f921594892">
* A logged in user can view an individual board
* * `GET api/boards/:id`
* * * <img width="649" alt="Screenshot 2023-12-07 at 7 31 47 PM" src="https://github.com/KG00D/Jello/assets/117706901/d03e67e2-9c90-4497-8eee-6b717d0a4a5c">
* A logged in user can create a board
* * `POST api/boards`
* * * <img width="395" alt="Screenshot 2023-12-07 at 7 32 49 PM" src="https://github.com/KG00D/Jello/assets/117706901/6e4be708-7c23-4478-8e1e-947073856b79">
* A logged in user can edit their board
* * `PUT api/boards/:id`
* * * <img width="395" alt="Screenshot 2023-12-07 at 7 32 49 PM" src="https://github.com/KG00D/Jello/assets/117706901/6e4be708-7c23-4478-8e1e-947073856b79">
* A logged in user can delete their board
* * `DELETE api/boards/:id`
* * * <img width="362" alt="Screenshot 2023-12-07 at 7 33 56 PM" src="https://github.com/KG00D/Jello/assets/117706901/b025e4c1-21e1-4d05-a984-ceea1353b9ec">

## Lists
* A logged in user can view lists for each associated board
* * `GET api/boards/:id/lists`
* * * <img width="687" alt="Screenshot 2023-12-07 at 7 35 48 PM" src="https://github.com/KG00D/Jello/assets/117706901/574664b2-6805-4ed6-8721-5e675af8e58c">
* A logged in user can create a list for an associated board
* * `POST api/boards/:id/lists`
* * * <img width="486" alt="Screenshot 2023-12-07 at 7 37 51 PM" src="https://github.com/KG00D/Jello/assets/117706901/6de2065d-d68f-40ba-a24e-3d4904d58f4c">
* A logged in user can edit a list for an associated board
* * `PUT api/lists/:id`
* * * <img width="486" alt="Screenshot 2023-12-07 at 7 37 51 PM" src="https://github.com/KG00D/Jello/assets/117706901/6de2065d-d68f-40ba-a24e-3d4904d58f4c">
* A logged in user can delete a list for an associated board
* * `DELETE api/lists/:id`
* * * <img width="362" alt="Screenshot 2023-12-07 at 7 33 56 PM" src="https://github.com/KG00D/Jello/assets/117706901/b025e4c1-21e1-4d05-a984-ceea1353b9ec">

## Cards
* A logged in user can view all cards on a board/list
* * `GET api/lists/:id/cards`
* * * <img width="547" alt="Screenshot 2023-12-07 at 7 39 51 PM" src="https://github.com/KG00D/Jello/assets/117706901/cb954612-c438-4549-a851-4b514925efee">
* A logged in user can create a card associated with a list and board
* * `POST api/lists/:id/cards`
* * * <img width="484" alt="Screenshot 2023-12-07 at 7 41 02 PM" src="https://github.com/KG00D/Jello/assets/117706901/1b1646a0-85a9-41fc-9abb-e84b83598935">
* A logged in user can update a card associated with a list and board
* * `PUT api/cards/:id`
* * * <img width="484" alt="Screenshot 2023-12-07 at 7 41 02 PM" src="https://github.com/KG00D/Jello/assets/117706901/1b1646a0-85a9-41fc-9abb-e84b83598935">
* A logged in user can delete a card associated with a list and board
* * `DELETE api/cards/:id`
* * * <img width="362" alt="Screenshot 2023-12-07 at 7 33 56 PM" src="https://github.com/KG00D/Jello/assets/117706901/b025e4c1-21e1-4d05-a984-ceea1353b9ec">

## Comments
* A logged in user can view all comments on a card
* * `GET api/cards/:id/comments`
* * * <img width="452" alt="Screenshot 2023-12-07 at 7 43 16 PM" src="https://github.com/KG00D/Jello/assets/117706901/ec9c10e7-6ed5-4b33-9bfe-c8aacc0b6905">
* A logged in user can create comments on a card
* * `POST api/cards/:id/comments`
* * * <img width="350" alt="Screenshot 2023-12-07 at 7 43 54 PM" src="https://github.com/KG00D/Jello/assets/117706901/a695c2be-03ac-42bd-8a2e-6f70b223f662">
* A logged in user can update comments on a card
* * `PUT api/comments/:id`
* * * <img width="350" alt="Screenshot 2023-12-07 at 7 43 54 PM" src="https://github.com/KG00D/Jello/assets/117706901/a695c2be-03ac-42bd-8a2e-6f70b223f662">
* A logged in user can delete comments on a card
* * `DELETE api/comments/:id`
* * * <img width="362" alt="Screenshot 2023-12-07 at 7 33 56 PM" src="https://github.com/KG00D/Jello/assets/117706901/b025e4c1-21e1-4d05-a984-ceea1353b9ec">
