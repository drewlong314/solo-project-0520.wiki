***
## `Users`
***
| Column Name      | Data Type| details  |
| ----------- | ----------- | -----------|
| id      | integer      |      not null, primary key      |
| username   | string        |   not null         |
| email   | string        |   not null, unique         |
| hashedPassword | string | not null |
| createdAt   | datetime       |   not null         |
| updatedAt   | datetime        |   not null         |


## `Notes`
***
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | not null, primary key |
| name    | string    | not null |
| content     | string    | not null |
| userId      | integer   | not null, foreign key |
| notebookId    | integer    | not null, foreign key |
| createdAt  | datetime  | not null |
| updatedAt  | datetime  | not null | 

## `Notebooks`
***
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | not null, primary key |
| name     | string    | not null |
| content     | string    | not null |
| userId      | integer   | not null, foreign key |
| createdAt  | datetime  | not null | 
| updatedAt  | datetime  | not null | 
