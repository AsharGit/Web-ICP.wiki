Welcome to the Web-ICP-9 wiki!

For this ICP we learned how to create a working application that can take an order.

## The first thing we do for this ICP is to modify the coffee app
### In the design section, we can add extra fields for two more toppings and add two buttons
### The summary button gives the details of the order and the order button sends the summary info to the provided email
![Design](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-9/designMain.png)
### The summary page is designed to provide the details of the order with the option to return back to the main page
![Design](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-9/designSummary.png)
## Next we code what we want our app to do when the buttons are clicked
![Output](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-9/order.png)
### We have click listeners to execute relevant functions when either of the buttons is clicked
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-9/listener.png)
## When the Summary button is clicked we check to see what checkboxes have been filled
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-9/codeSummary.png)
### Next we call the createOrderSummary function to format our order
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-9/codeFormat.png)
### We use this information to display our order summary in the summary view
![Output](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-9/summary.png)
## When the Order button is clicked we execute code similar to summary
### The change for Order button is instead of opening another view within the app, we create an email instance
![Code](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-9/codeEmail.png)
### We use the email provided and the format from createOrderSummary to fill the body of the email
![Output](https://github.com/AsharGit/Web-ICP-1/blob/main/Documentation/Mobile-ICP-9/email.png)




