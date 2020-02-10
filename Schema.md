## users

| column name     	| data type 	| details               	|
|-----------------	|-----------	|-----------------------	|
| id              	| integer   	| not null, primary key 	|
| first_name      	| string    	| not null              	|
| last_name       	| string    	| not null              	|
| email           	| string    	| not null, indexed     	|
| img_url           	| string    	| not null               	|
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
* default img_url
* country inclusion big ole country dropdown (constant)

## rat routes

| column name  	| data type 	| details              	|
|--------------	|-----------	|----------------------	|
| id           	| integer   	| not null, primary ke 	|
| user_id      	| integer   	| not null, foreign     |
| longitude    	| float     	| not null             	|
| latitude     	| float     	| not null             	|
| scale        	| float     	| not null             	|
| route_name   	| string    	| not null             	|
| distance     	| integer   	| not null             	|
| duration     	| integer   	| not null             	|
| rodent_count 	| integer   	| not null             	|
| waypoints    	| string    	| not null             	|
| created_at   	| datetime  	| not null             	|
| updated_at   	| datetime  	| not null             	|
* be unique name to user

## waypoints

| column name  	| data type 	| details              	|
|--------------	|-----------	|----------------------	|
| id           	| integer   	| not null, primary ke 	|
| route_id     	| integer   	| not null, foreign     |
| longitude    	| float     	| not null             	|
| latitude     	| float     	| not null             	|
| created_at   	| datetime  	| not null             	|
| updated_at   	| datetime  	| not null             	|

## comments

| column name 	| data type 	| details              	|
|-------------	|-----------	|----------------------	|
| id          	| integer   	| not null, primary ke 	|
| route_id  	| integer   	| not null, foreign     |
| author_id   	| integer   	| not null, foreign     |
| content     	| string    	| not null             	|
| response_id  	| string    	|                      	|
| created_at  	| datetime  	| not null             	|
| updated_at  	| datetime  	| not null             	|
* response_id is optional

## friends

| column name 	| data type 	| details              	|
|-------------	|-----------	|----------------------	|
| id          	| integer   	| not null, primary ke 	|
| user1_id    	| integer   	| not null             	|
| user2_id     	| integer   	| not null             	|
| created_at  	| datetime  	| not null             	|
| updated_at  	| datetime  	| not null             	|
* make user1 and 2 unique pairs