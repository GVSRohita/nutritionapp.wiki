# Nutrition Application Documentation 

### Student Name 1: Rohita Goparaju
### Class id: 8 
### Lab id : 6_1
### Contribution: Coding, Video, wiki and UI

### Student Name 2: Sahaja Adavelli
### Class id: 1 
### Lab id : 6_1
### Contribution: documentation and testing along with error handling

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

**In order to design the application these are the prerequisites that are to be followed:**

1. Ensure all the software such as WebStorm, Angular, NodeJS and Bootstrap available and handy 

2. Create API keys for the nutrition search and text to speech conversion 

3. Have access to accounts like Creately in order to create mockup designs for the UI  

4. Create Github account and add extensions like Zen hub in order to create and resolve the issues if any. 

The Implementation steps: 

1. In order to develop the application, I have created the pages for the login, register and the nutrition components: 

  <img width="1080" alt="folders-in-index" src="https://user-images.githubusercontent.com/22124420/64468859-294a3100-d0ef-11e9-9e74-8e563235e418.PNG">

2. For the routing we have used the router modules in the required pages 
 
<img width="1080" alt="routing-example-1" src="https://user-images.githubusercontent.com/22124420/64468864-2f401200-d0ef-11e9-93c3-c71537488401.PNG">
<img width="1080" alt="routing-example-2" src="https://user-images.githubusercontent.com/22124420/64468867-31a26c00-d0ef-11e9-80c6-839c28ab567c.png">
<img width="1080" alt="routing-example-3" src="https://user-images.githubusercontent.com/22124420/64468869-336c2f80-d0ef-11e9-99f0-09735d0b3637.PNG">

3. For the local storage I have used the localStorageService in the persistence typescript file. 

<img width="1080" alt="local-storage" src="https://user-images.githubusercontent.com/22124420/64468862-2cddb800-d0ef-11e9-84c9-250265fbf63b.PNG"> 

4. All the validations such as store on local storage, verify id, verify password, check logged in and logout are done in the persistence typescript file 

<img width="1080" alt="validations" src="https://user-images.githubusercontent.com/22124420/64468871-38c97a00-d0ef-11e9-9d83-ff6ef9c020c0.PNG">
<img width="1080" alt="validations-2" src="https://user-images.githubusercontent.com/22124420/64468874-3e26c480-d0ef-11e9-9a06-6561e1bd50db.PNG">
<img width="1080" alt="validations-3" src="https://user-images.githubusercontent.com/22124420/64468875-3ff08800-d0ef-11e9-8960-e7101bff6a28.PNG">

5. In the nutrition component I have added the service for the nutrition search  

 <img width="1080" alt="api" src="https://user-images.githubusercontent.com/22124420/64468877-4252e200-d0ef-11e9-8cf1-b3d51cb4741d.PNG">

6. Also, I have done the same for the text to speech conversion api service. 

 <img width="1080" alt="speech" src="https://user-images.githubusercontent.com/22124420/64468870-36672000-d0ef-11e9-8356-3928a5613695.PNG">

### Output pages: 

Registration Page:

User registers by giving the required details and the details are stored in local storage  

<img width="1080" alt="registration" src="https://user-images.githubusercontent.com/22124420/64468971-7975c300-d0f0-11e9-8fe1-6a6b7a3a6c75.PNG">

Login Page: 

User enters the user id and password to login into the page and if the credentials are valid the user logs in to the page 

If the user is not valid then in error is popped as authentication failed in the page 

<img width="1080" alt="login" src="https://user-images.githubusercontent.com/22124420/64468969-7975c300-d0f0-11e9-990c-fbaf9de88c48.PNG">
 
Nutrition Report Page and Displaying details: 

When the user logins the page is redirected to the nutrition page 

The details such as weight and calories once the user types the specified food item are displayed on the click of the button in the page 

The text to speech API also works on the click of the button 

<img width="1080" alt="nutrition" src="https://user-images.githubusercontent.com/22124420/64468970-7975c300-d0f0-11e9-8577-0789758caf36.PNG">
 

Logout: 

Once the user gets the necessary details, the logout button helps the user to successfully logout from the page. 

### Topics learnt from the assignment: 

Using HTML5, CSS, TypeScript and Bootstrap: 

1. We have learned that the routing plays a major role in creating single page applications 

2. The local storage is too quick and very helpful in most of the applications 

3. Getting the necessary details by using the API calls 
