Welcome to the Web-ICP-11 wiki!

Our objective for this ICP is to create an application that uses the built in sensor functions of android
## The initial project gives us a home screen with 4 buttons: Locate me, Take photo, Record, Storage
### Clicking on each button takes takes you to a new view where we have to add some functionality
![App](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-11/home.png)
# The first part of the ICP asks us to make changes to the location code 
### When "Locate me" button is clicked the GPS shows the location of the user
### We ask user for permission and then use the GPS to get longitude and latitude coordinates to set current location
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-11/codelocation.png)
### The output shows the location of the user, however due to an unknown error I was unable to produce the output
![App](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-11/location.png)
# Second part of the ICP involves taking a picture with the camera
### We add permission similar to previous task which allows us to use the camera functionality
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-11/codecamera.png)
### Once granted permission, clicking on the take photo button takes us to camera and we can save the captured picture
![App](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-11/camera.png)
# Third part of the ICP has us record and save a audio file
### For this task we create an audio file and set the source to mic
### We also add output and encoding source for the audio and set an error handling message if an exception is thrown
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-11/coderecord.png)
### When I was testing the audio recording on the emulated android it did not work
### Using it on a real phone however produced the desired audio output
# Final task of the ICP is to append the inputted text and save it to the file
### saveTofile function opens the output file and goes into appending mode
### Any input added to the text field gets appended to the file once the Save button is clicked
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-11/codesave.png)
### retrieveFromFile opens the input file and reads the text line by line
### using StringBuilder we retrieve the entire input stream
### This is converted to string and displayed as text on screen
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-11/coderetrieve.png)
### Output when Open button is clicked
![App](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-11/textsave.png)



