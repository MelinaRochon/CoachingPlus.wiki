## Meeting minutes:
**With the team**: an average of 12 hours per week

**With the client**: Total of 5 hours via Google meet. We also regularly discussed the project in person and were in continuous communication with the client over the semester.

**With the TAs**: Had meetings every three weeks with Ruchitha Yathiraj—a total of 3 times, including a code review with both TAs that lasted 30 minutes. 

**With the professor**: We met with the professor once at the beginning of the semester to discuss possible solutions for our database conception and ideas for deploying our project on the app store. 


## Contribution from each member

Since we are only a group of two members, we felt more comfortable and efficient to work alongside each other. Therefore, the separation of work does not reflect the totality of our individual contribution. 

**Mélina Rochon (average of 15 hours per week)**
* Assured continuous communication with the client 
* Coach-side wireframes (approx. 8 hours) 
* Coach-side UI + Linking between pages (approx. 15 hours) 
* Implemented user Authentication, using Firebase (approx. 4 hours) 
* Implemented the location input (with the choice of redirecting the user to Apple Maps) (approx. 5 hours) 
* Implemented the audio recording button (approx. 1 hour) 
* Linked the application to Firebase (created models, dtos and managers and linked them to the appropriate pages) (approx. 40 hours) 
* Added comments in main files and updated Model files (20 hours)

**Caterina Bosi (average of 15 hours per week)**
* Assured proper communication with the TAs and the prof 
* Landing pages and player-side wireframes (approx. 8 hours)
* Updated wiki pages on weekly basis after client meetings (approx. 2 hours total) 
* Landing pages and player-side UI + Linking between pages (approx. 15 hours) 
* UI page navigation menu (approx. 3 hours) 
* Linked the application to Firebase (created models, dtos and managers and linked them to the appropriate pages) (approx. 40 hours) 

## Encountered issues

Throughout the semester, we encountered a few issues regarding technical aspects, conception uncertainties and material availability. Here is a list of some of them:
* One of our team members did not have a Mac computer at the beginning of the semester. Since IOS application development is done exclusively on Apple products, this was a problem. We tried using a virtual machine hosted on a windows computer. Unfortunately, that did not work. To resolve this issue, a friend of ours provided the member with a MacBook for the duration of this project. 
* We were unsure of which database to use to fulfill our needs. After a meeting with the professor, we decided to use Firebase to store our data and Google Drive to store audio and video files (the url of these files will be stored in Firebase)
* Initially, we named our project “Coaching Plus”. However, after some research we became aware of other products with the same name. As this could have become a problem in the future, we decided to name our project “GameFrame”. 
* When a coach added a player to a team, the database schema we chose to follow initially would require the player’s account to already exist, without having the player configure their account first and sign up on their own. To solve this issue, we redesigned our database setup to allow the coach to add temporary players to their team without requiring them to have an account. Once a player signs up with the same email used by the coach and the team access code, they would then be added as a “real” player in our database. 
* We encountered a navigation bar issue, where we can’t see the navigation bar (with access to all main pages) on certain pages. To fix this issue, we had to change the initializer on a different view page. 
* Title pages (navigationTitle) were too long, and Apple doesn’t have a functionality to show a title on multiple lines. Therefore, we had to add a field in the database named nickname, and can’t be longer than 10 characters, to solve this issue. 
* We encountered a few difficulties when it came time to show the correct landing page of the authenticated user. To solve this issue, we added a field in the database, under User, where we would enter the userType (coach or player) when the user signs up. This helped us link the correct main page to the authenticated user. 
* We also encountered code-related issues. However, we managed to fix 95% of all flagged errors. 


## Documents created

Project Calendar:[link](https://docs.google.com/spreadsheets/d/1TlsZFeizyludfOE0fNt_GYr6_eiEs3U6bqNwhi4r7sg/edit?usp=sharing)   
Figma: [link](https://www.figma.com/proto/MBkmZgCyCSmgIrTXSMx1rM/Untitled?node-id=0-1&t=hA0sr0YLeuzUn1sK-1)   
Requirements list: [link](https://docs.google.com/spreadsheets/d/1CJLT4SDs5RpLbq5pJTH5_5ZhLUJabJ3lFq47XQgImNg/edit?usp=sharing)   
Firebase: available on request. Please contact members.   
Final presentation - Winter: [link](https://docs.google.com/presentation/d/19I40HZ4wP6WYJpntovk7Skw03CDA6r5KRGZpbTH4ZW8/edit?usp=sharing)   
Database schema: [link](https://drive.google.com/file/d/1mxy6GDN8p0g3LNVczYMOt0-c2c5M4O0S/view?usp=sharing)   

## Have you achieved what you planned for the first semester?

We have mostly achieved everything we had planned initially for the first semester. We have successfully implemented the UI we had planned using Figma wireframes and have connected it with our Firebase database. Here are some of the main functionalities that a coach and a player can execute using our application. 

A user is able to create an account and sign in as a coach or as a player. A coach can add their teams and players, and schedule games. They can start an audio recording, a scheduled game or an impromptu game. A coach can view all transcripts associated with a previous game. 

A player can be added to a team and create their account using their email and a team access code. Once logged in, they can see the teams they are part of. They can also view past and future games played by the team, and the feedback that is assigned to them. They can also add themselves to a team by entering the team access code. 

We are hoping to finish the text-to-speech functionality by April 15th. 

## Plan for the second semester
For the fall semester, we plan on implementing the watchOS functionality. We will also be doing thorough testing using test cases, unit testing, along with testing in a real environment in a real-time game. We also plan on implementing the video recording functionality (key moments) by the start of the second semester. If time lets us, we would like to focus on the styling of our application. Finally, we are planning on deploying it on the App Store. 
