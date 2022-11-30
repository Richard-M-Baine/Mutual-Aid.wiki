# Sign Up / Basic authentication

I am a disabled individual who is unable to easily leave the house.  
I wish to be able to signup an account that has basic user authentication (ie password) protection. 
I will be able to enter in a username, email, and password. 

If I am not logged on I can go to /login and login with my email and password.  If I am not signed up I can go to /signup and sign in.  I will be redirected to /home if I am logged in and attempt to do either. Validations will appear if I fail to enter in data correctly. 

# non logged in individuals

2- As a non logged in user I will not be able to see any information posted by an individual.  This helps preserve a modicum of privacy from web scraping etc.  

# posting a request for help

3- As the individual in part 1, who successfully logged in,  I can request for someone to do my grocery shopping for me.  In a "text area" I can submit up to 2000 characters allowing me to explain as much or as little of my situation as I want.  This will be available via the /post route. The only data that will appear to the general public is the information I enter. I can also update this information and delete the request after it was fulfilled or whenever I choose to do so. (Create, Edit, Delete for requests) 

# groups / charities 

4- As a director / volunteer for a food bank I can post information regarding the services we offer.  This will be available via the /service route.  I will have to sign in as an individual for this to happen.  The display will be in a different page compared to a request a user submits a request for help but is also fully editable and can be deleted at will (CRUD for groups).    


# messaging (bonus feature one)

5 - as a volunteer who signed up the same way as in part 1 I can message the person stating that I am going grocery shopping myself and have no problem picking things up.  This is via /message/requestId (Read and Create).

6- as the requestee I can give my address (I only gave the town) and state that I will pay in cash / zelle for the cost of groceries and maybe 5 dollars in gas.  (There will be no for profit transactions as per user agreement). (Read and Create)

# karma

7- "karma feature" both sides can submit positive "karma" similar to as in reddit which help weed out bad individuals.  Edit and Read (starts at 0). 

# google maps api 

8- as a volunteer I can use google maps api to search by distance for opportunities.  As a person in need of assistance I can do the same thing to find charity listings near me.   

# basic search 

9- as the volunteer / requestee I can search for requests and / or groups        