
![Schema v1](https://github.com/KG00D/Jello/assets/81718345/e5f011ce-27ae-4214-885f-4744ae051984)


# Users

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| email | string(255) | not null, unique |
| username | string(64) | not null, unique |
| firstName | string(64) | not null |
| lastName | string(64) | not null |
| hashed_password | string(255) | not null |

# Boards 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| name | string(64) | not null |
| isPublic | boolean | not null |
| backgroundImage | string(255) | not null |
| userId | int | not null |

* `userId` references `users` table

# Lists

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| title | string(20) | not null |
| boardId | int | not null |

* `boardId` references `boards` table

# Cards 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| name | string(64) | not null |
| description | text(1000) | not null |
| listId | int | not null |

* `listId ` references `lists` table

# Comments

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| commentText | text(1000) | not null |
| userId | int | not null |
| cardId | int | not null |

* `userId` references `users` table
* `cardId ` references `cards` table

# UserBoards

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| userId | int | not null |
| boardId | int | not null |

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

# CardLabels

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| cardId | int | not null |
| cardColor | string(20) | not null |

* `cardId ` references `cards` table