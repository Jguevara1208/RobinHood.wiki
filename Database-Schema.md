## Users
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| first_name      	| string(50)  	| not null         	|
| last_name       	| string(50)  	| not null         	|
| email          	| string(150) 	| not null, unique 	|
| hashed_password 	| string(255) 	| not null         	|
| buying_power       	| float        	| not null         	|
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

<br>
<br>

## Assets
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| user_id       	| integer  	| foreign key        	|
| symbol        	| string(10)  	| not null         	|
| shares          	| float 	| not null      	|
| average       	| float 	| not null         	|
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

- user_id references Users(id)

<br>
<br>

## Lists
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| user_id       	| integer  	| foreign key        	|
| list_name       	| string(50)  	| not null         	|
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

- user_id references Users(id)

<br>
<br>

## ListsSymbols
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| list_id       	| integer  	| foreign key        	|
| symbol        	| string(50)  	| not null         	|
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

- list_id references Lists(id)


<br>
<br>

## Stocks
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| name          	| String(50)  	| not null, unique      |
| symbol        	| string(10)  	| not null         	|
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|


<br>
<br>