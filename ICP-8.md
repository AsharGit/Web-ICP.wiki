Welcome to the Web-ICP-8 wiki!

For this ICP we learned the basics of making a mobile application using Android Studio


## We start this ICP by setting up how the login screen looks
### In the design section, we can add fields for username and password and a button to login
![Design](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-8/logscreen.png)
### We also design a home page to redirect to once the correct credentials are entered
![Design](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-8/homescreen.png)
## Next we create the behavior for what happens when the login button is clicked
### We set if else condition to check for empty strings and invalid input
### If the username and password match "Admin" the click redirects to the home screen
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-8/onclick.png)
### The code below allows us to switch views, it is used in both login and home screen
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-8/redirect.png)
### notification function prompts with an appropriate message if incorrect credentials are entered
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-8/notification.png)
## Login Screen
![Output](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-8/login.png)
## Empty input prompts alert
![Output](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-8/empty.png)
## Invalid input prompts alert
![Output](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-8/invalid.png)
## Once the correct credentials are entered we are redirected to the home screen
### This is a simple home screen with a button to logout which redirects back to the login screen
![Output](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-8/home.png)



