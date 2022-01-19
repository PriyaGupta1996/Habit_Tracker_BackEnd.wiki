### Login page **/**

User login page via Google Account. Saves time of user and doesn't through the user away seen lot of details to be filled hence easy and simple UI was required for this.


### Home Page **/home**
	
The page where user land when a successful login is done via Google account. The user can create new habits, show all habits. The user can also see the profile and a logout option. Here's where user can also see all the notifications in the notification menu.

> ### Create New Habit **/habit/new**
This takes user to a new page where the user needs to create the new habit for a new goal or already created goal. The user needs to fill the following details:-
1. **Goals Name:** This is a drop down of already created goals. If the goal is not appearing in the drop down, user can create the goal then and there as it’s a text field drop down. 
1. **Goal Date :** Calendar view where user can select the date till when the goal should be achieved. 
1. **Habit Name :** Name of the habit which user wants to inculcate for the goal. 
1. **Time:** Days of week and hours of day at which user needs a  reminder. 24 hour format. 

```
Note: The time user selects, not only sets the reminder for him but also sets a status check notification which will be exactly one hour after the reminder went. This status check will take the input from user if the task/Habit was done or not.
```

> ### Show all goals 
This shows all the goals of the user. 
Goal when clicked **/goal/:{id}**
1. Clicking on the goal takes user to a new page where all habits corresponding to that goal is there. Also user can the progress of the goal till that date. 
1. User's progress is recorded on the basis of consistency of following his/her habits. The habit done even one out of 4(lets say) times in a day will be taken as a green sign as it shows user is consistent.
1. Inconsistency for more than 3 days in a row, triggers a notification of self help to the user to remind him about the goal, the date and an amazing quote over creation of habits and consistency which can motivate the user. 
1. User can see the current week data by default and can toggle to different weeks as well to view the data.
