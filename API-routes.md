### Post details of the users

Data sent from to User table which came from google account

**Request**  
```
POST  /register

{
	name:
	email:
	mobile:
	social_link:
	photo:
}

```
	
**Response**
200 OK
	

***



### Get details of user's goals.

Data fetched from tables to be shown in "Show all goals".

**Request** GET   /goal


**Response**
```
[
	{
	Id:
	name:
	date:
	}
	
	{
	Id:
	name:
	date:
	}
	.
	.
	.
]
```

***

### Get details of goal and habits to show as chart.

Data to be fetched to be shown on the visual format to the user about the goal and the habits related to it.

**Request** GET   /goal/:{id} ? from: to:

**Response**
```
{
	goal_name:
	goal_date:
	habits:
		[
			{
			Id:
			Name:
			Done:
			}
			
			{
			Id:
			Name:
			Done:
			}
			
			.
			.
			.
		]
}
```

***

### Post details of the new habit.
Data sent for creation of new habit


`GET  /goal is used here.`



**Request**
```
POST  /habit

{
	goal_id:
	goal_name:
	goal_date:
	habit:
	day: []
	time:[]
}
```

**Response** 200 OK

***

	
