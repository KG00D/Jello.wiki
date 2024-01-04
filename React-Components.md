### React Components
Within Jello there are many different components and modals

### Homepage
A page for Users that are not logged in to either sign up, log in as an existing user, or log in as our demo user. This page also shows examples of a board and a card's details. 

### Sign Up Modal
A modal that allows a User to create an account, requiring an email, a username, a first and last name, and a password.

### Login Modal
A modal that allows a User to log in as an existing account.

### Landing Page
A page for logged in Users to view their existing boards, as well as any boards that are shared with them (feature coming soon!)

### Navigation Bar
A panel across the top of all pages that allows a User to return to their Landing Page, create a new Board, and their Account info.

### Side Panel
A panel on the left side of a board's page that shows the user's boards, as well as any boards that are shared with them (feature coming soon!)

### Create Board Modal
A modal that pops down from the Navigation Bar that allows a User to create a new board, giving them background color options, privacy options, and a field to name the new board. 

### Board Details
The main page of a Board, showing a its Lists and associated Cards. Users are also able to add a new List to the Board. 

### List Details
This component lives on the Board Details component, which shows a User the Cards that are associated with that list. 

### Edit List Modal
This component lives on the List Details component, and only gets rendered when a User is actively editing the List's title.

### Card Details
This component lives on the List component, which shows the Cards that have been created. 

### Add Card 
This component lives on the List Details component as well, and allows a User to create a new Card to add to a List.

### Edit Card
This component only shows when a User clicks on a certain Card, and shows the Card's description (if it has one), as well as any comments that exist on the Card. 

### Create Comment
This component lives on the Edit Card component, allowing a User to post a Comment.

### Comment Details
This component lives on the Edit Card component, showing the User any comments that have been posted on that particular Card, in reverse timeline order.

### Edit Comment
This component replaces a selected Comment when the Comment's edit button is clicked. It allows the User to edit a Comment, assuming they were the one that posted that Comment. 

### Delete Comment
This component only shows when a Comment's delete button is clicked. It prompts the User to delete a Comment, assuming they were the one that posted that Comment. 