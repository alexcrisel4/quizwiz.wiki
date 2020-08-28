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
| subject | String | not null | 

# Questions 
| Column Name | Data Type | Details |
| :------------- | :----------: | -----------: |
| id | Integer | not null, primary key |
| body | text | not null |
| quiz_id | Integer | not null | 


# Answers 
| Column Name | Data Type | Details |
| :------------- | :----------: | -----------: |
| id | Integer | not null, primary key |
| body | Text | not null | 
| correct | Boolean | not null |
| question_id | Integer | not null |

# Quizzes Taken 
| Column Name | Data Type | Details |
| :------------- | :----------: | -----------: |
| id | Integer | not null, primary key |
| quiz_id | Integer | not null |
| user_id | Integer | not null |


