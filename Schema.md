# Users
| Column Name      | Data Type    | Details    |
| :------------- | :----------: | -----------: |
|  id | Integer  | not null, primary key    | 
| name   | String | not null | 
| email | String | not null, indexed, unique |
| password digest | String | not null |
| session token | String | not null, indexed, unique |

# Quizzes 
| Column Name | Data Type | Details |
| :------------- | :----------: | -----------: |
| id | Integer | not null, primary key | 
| title | String | not null | 
| user_id | Integer | not null | 
