# Users

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| email | string | not null |
| password | string | not null |

# Boards 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| name | string | not null |
| visibility | boolean | |
| backgroundImageId | int | not null |
| userId | int | not null |

* `userId` references `users` table

# Lists

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| title | string | not null |
| boardId | int | not null |

* `boardId` references `boards` table

# Cards 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| description | text | |
| boardId | int | not null |
| listId | int | not null |

* `boardId` references `boards` table
* `listId ` references `lists` table

# Comments

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| commentText | text | not null |
| userId | int | not null |
| boardId | int | not null |
| listId | int | not null |
| cardId | int | not null |

* `userId` references `users` table
* `boardId` references `boards` table
* `listId ` references `lists` table
* `cardId ` references `cards` table

# UserBoard

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| userId | int | not null |
| boardId | int | not null |
| isAdmin | boolean | |

* `userId` references `users` table
* `boardId` references `boards` table

# CardMembers

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| memberId | int | not null |
| cardId | int | not null |

* `memberId ` references `users` table
* `cardId ` references `cards` table