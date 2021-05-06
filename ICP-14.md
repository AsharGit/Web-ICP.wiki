Welcome to the Web-ICP-14 wiki!

Our objective for this ICP is to learn how to use the calendar, add events and create an APK for our project.


## 
## In this ICP we are designing a calendar which will display todays date and allow the user to create events
### We begin by using the base design of notification app provided to us
### We can add a a couple of text views to display the dates
## The first task of our ICP is to add a calendar view to have a clickable calendar
### We can add the calendar view in our design screen
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-14/design.png)
## The next task is to display the current date when the application runs
### We use Calendar to get the date and use SimpleDateFormat to format our current date
### We save it as a string and modify it in our text view
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-14/codetoday.png)
### The date is displayed in the format: Month/Day/Year
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-14/today.png)
### We also modify the displayed date when a different date is clicked
### We set our date change listener to check for when a new date is clicked
### We retrieve the month, day, year as ints and save them as variables so we can use them to create events later
### We set the same format as before MM/DD/YYYY and modify it in text view
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-14/codeselect.png)
### Displayed date when clicked on the calendar
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-14/selected.png)
## Our third task is to create an event
### We have our date selected and saved in variables so now we can create an event using a button
### The button has a onClick listener so when the ADD button is clicked we run the insert function
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-14/codebutton.png)
### The insert function launches a new intent in the calendar
### Here we can use the previously saved date and add the title, description, location for the event
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-14/codeinsert.png)
### The resulting launched instance with the populated information
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-14/create.png)
### We can save this instance and it gets stored in the calendar
### We can view it by clicking on it in the calendar
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-14/event.png)
## Our final task of the ICP is to generate a signed APK of the source code
### Using an APK allows us to publish our application to the Google play store
### We can go through and fill out the information for the key
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-14/apk.png)
### Saving our information gives us confirmation of the creation of the APK
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-14/success.png)




