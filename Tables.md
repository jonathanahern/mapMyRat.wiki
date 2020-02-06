## users

| column name     	| data type 	| details               	|
|-----------------	|-----------	|-----------------------	|
| id              	| integer   	| not null, primary key 	|
| first_name      	| string    	| not null              	|
| last_name       	| string    	| not null              	|
| email           	| string    	| not null, indexed     	|
| password_digest 	| string    	|                       	|
| session_token   	| string    	| not null, indexed     	|
| birthday        	| date      	| not null              	|
| gender          	| string    	| not null              	|
| country         	| string    	| not null              	|
| subscribed         	| boolean    	| not null              	|
| created_at  	        | datetime  	| not null              	|
| updated_at     	| datetime  	| not null              	|
* index on email, unique: true
* index on session_token, unique:true
* gender inclusion m/f
* country inclusion big ole country dropdown (constant)

## workout

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| date        	| date      	| not null              	|
| distance    	| integer   	| not null              	|
| duration    	| integer   	| not null              	|
| calories    	| integer   	| not null              	|
| description 	| string    	| not null              	|
| user_id     	| integer   	| not null, foriegn key 	|
| route_id    	| integer   	| foreign key           	|
| created_at  	| datetime  	| not null              	|
| updated_at  	| datetime  	| not null              	|
* index on date

## routes

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| date        	| date      	| not null              	|
| distance    	| integer   	| not null              	|
| duration    	| integer   	| not null              	|
| calories    	| integer   	| not null              	|
| description 	| string    	| not null              	|
| user_id     	| integer   	| not null, foriegn key 	|
| route_id    	| integer   	| foreign key           	|
| created_at  	| datetime  	| not null              	|
| updated_at  	| datetime  	| not null              	|
