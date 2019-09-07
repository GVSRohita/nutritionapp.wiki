# Nutrition Application Documentation 

## Agenda of the assignment:  

The main motto of the assignment is to create a Single Page Application using Angular. In this assignment the routing into various tabs is accomplished without loading the whole page. Hence it improves the performance of the page. 

### Steps followed to achieve the assignment: 

1. Design of the user interface using Creately for a mock up design. 

2. Understanding the usage of routing in developing Single Page Application and using the same to develop our application. 

3. Using the local storage functionality to achieve the login of a user or registering a new user. 

4. Using the API call in order to fetch the data from the service to display the calories and weight in grams of an item entered 

5. Also, using the text to speech API in order to get the details of the product entered in the form of speech 

6. Achieving the design look to match our mockup UI 

7. Styling the application using CSS and Bootstrap 

### Design and Implementation steps: 

**In order to design the application these are the prerequisites that are to be followed: **

1. Ensure all the software such as WebStorm, Angular, NodeJS and Bootstrap available and handy 

2. Create API keys for the nutrition search and text to speech conversion 

3. Have access to accounts like Creately in order to create mockup designs for the UI  

4. Create Github account and add extensions like Zen hub in order to create and resolve the issues if any. 

The Implementation steps: 

1. In order to develop the application, I have created the pages for the login, register and the nutrition components: 

  ![](file:///C:/Users/gvsrohita/ASE/ASE3-Screenshots/code%20screen%20shots/folders-in-index.PNG)

2. For the routing we have used the router modules in the required pages 

 

 

 

3. For the local storage I have used the localStorageService in the persistence typescript file. 

 

4. All the validations such as store on local storage, verify id, verify password, check logged in and logout are done in the persistence typescript file 

 

 

 

 

5. In the nutrition component I have added the service for the nutrition search  

 

Also, I have done the same for the text to speech conversion api service. 

 

Output pages: 

Registration Page: 

User registers by giving the required details and the details are stored in local storage 

 

Login Page: 

User enters the user id and password to login into the page and if the credentials are valid the user logs in to the page 

If the user is not valid then in error is popped as authentication failed in the page 

 

Nutrition Report Page and Displaying details: 

When the user logins the page is redirected to the nutrition page 

The details such as weight and calories once the user types the specified food item are displayed on the click of the button in the page 

The text to speech API also works on the click of the button 

 

 

Logout: 

Once the user gets the necessary details, the logout button helps the user to successfully logout from the page. 

Topics learnt from the assignment: 

Using HTML5, CSS, TypeScript and Bootstrap: 

1. We have learned that the routing plays a major role in creating single page applications 

2. The local storage is too quick and very helpful in most of the applications 

3. Getting the necessary details by using the API calls 
