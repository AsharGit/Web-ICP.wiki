Welcome to the Web-ICP-13 wiki!

Our objective for this ICP is to use Speech to Text functionality in our android application

# For this ICP we add a few functionalities to make our application more interactive
## We start with a base code provided to us in class which allows us to convert speech to text
### We check to see if the Text to speech functionality loads correctly and if not we send an error message to user
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-13/codegreet.png)
### We can modify the code to greet the user with a "Hello" when the application first starts
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-13/greet.png)
## We need to now set up a prompt to respond to the user's statements
### We use if statements to set up speak responses when the application hears certain keywords
### We also set up setText statements to show what is being said by Text to Speech
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-13/prompt.png)
### If the user responds with a "Hello" they are asked for their name and they can reply by introducing themselves
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-13/name.png)
### The application is then able to use the setName function to record the user's name and store it for later use
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-13/setname.png)
### The application responds back using their name
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-13/name2.png)
## Next we give our application the ability to respond to 3 specific scenarios
### If the user mentions they are unwell, the application asks the user to describe their symptoms
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-13/unwell.png)
### If the user thanks the medical buddy application, the application responds using the getName function
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-13/getname.png)
### This allows the function to retrieve the previously stored name and respond back using their name
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-13/thanks.png)
### Finally, if the user mentions medicines, the application suggests medicines for a fever
![](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-13/medicines.png)





