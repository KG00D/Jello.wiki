
![Schema v2](https://github.com/KG00D/Jello/assets/81718345/e1f95b44-f4b3-4531-b4c2-d167d425247b)


# users

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| email | string(255) | not null, unique |
| username | string(64) | not null, unique |
| first_name | string(64) | not null |
| last_name | string(64) | not null |
| hashed_password | string(255) | not null |

# boards 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| name | string(64) | not null |
| is_public | boolean | not null |
| background_image | string(255) | not null |
| user_id | int | not null |

* `user_id` references `users` table

# lists

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| title | string(20) | not null |
| board_id | int | not null |

* `board_id` references `boards` table

# cards 

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| name | string(64) | not null |
| description | text(1000) | not null |
| list_id | int | not null |

* `list_id` references `lists` table

# comments

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| comment_text | text(1000) | not null |
| user_id | int | not null |
| card_id | int | not null |

* `user_id` references `users` table
* `card_id` references `cards` table

# userboards

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| user_id | int | not null |
| board_id | int | not null |

* `user_id` references `users` table
* `board_id` references `boards` table

# cardusers

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| user_id | int | not null |
| card_id | int | not null |

* `user_id` references `users` table
* `card_id` references `cards` table

# cardlabels

| Column Name | Data Type | Details |
| --- | --- | --- |
| id | int | PK, not null |
| card_id | int | not null |
| card_color | string(20) | not null |

* `card_id` references `cards` table