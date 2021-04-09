Welcome to the Web-ICP-10 wiki!

Our objective for this ICP is to create an application that uses an API to parse and display information

# The code
### We are given five tasks, the first task is to create a connection to a URL
### We use the URL "https://earthquake.usgs.gov" for our application and access their API for information
### Once a connection is made, we use the GET method to retrieve information from the API
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-10/url.png)
### Next, we use BufferedReader to read the input and then loop to append lines to a StringBuilder until we reach the end
### We store this input as a string in jsonResponse
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-10/store.png)
### Now with our input string, we create a JSONObject to parse it for key information which we can use to build our earthquake object
### We loop to extract the values of magnitude, place, time, and URL
### We use this info as parameters to create an Earthquake object and add to our list
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-10/object.png)
### An intent is used to open a new activity in the browser once an item in the list is clicked
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-10/intent.png)
### The permission code in needed for internet functionality
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-10/permission.png)
# The application
### The home screen displays a list of earthquake objects displaying key info
![App](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-10/home.png)
### When a item in the list is clicked, a browser window opens to display the information about the earthquake
![App](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-10/browser.png)





