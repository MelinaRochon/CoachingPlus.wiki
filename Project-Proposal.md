## Outline
#### Description
Our project details an application that would help soccer coaches record and store player feedback during a match. Before a game, the coach could enter his team’s details, including the players’ names or jersey numbers. The coach could set his phone up with the camera view facing the field. To do so, a tripod is recommended. Ideally, they would have the application running on their iPhone and Apple Watch. However, we will offer other options in case a device listed above is unavailable. For the sake of this proposition, we will assume the user has an iPhone and an Apple Watch. 
#### Scope
IOS Application + available on apple watch, using video + voice recording, text-to-speech software
#### Game Real-Time Recording
During the game, the coach could press the button on their watch and speak into it to give feedback to the team or a specific player. This feedback would then be translated into written words and optionally assigned to the player it was referring to (using the names/jersey numbers of the players as previously entered) using a voice recognition software. Video footage would be taken on the coach’s phone simultaneously so the coach and players can view the footage with the recorded comments later on. 
#### Post-Game Transcript
At the end of the match, the coach can access the transcript of his comments and filter it as they please (ex. keywords, time of recording). He can also manage and check comments on players' profiles. Using the footage taken, the coach could also get replays of moments where comments were added, and see key moments of the game. 

## Team Members and Roles
Caterina Bosi - 300214914
<br/>[cbosi019@uottawa.ca](mailto:cbosi019@uottawa.ca)
<br/>Enrolled in a COOP program
<br/>Co-Project Manager - Communication with academic personnel

<br/>Mélina Rochon - 300238765
<br/>[mroch072@uottawa.ca](mailto:mroch072@uottawa.ca)
<br/>Enrolled in a COOP program
<br/>Co-Project Manager - Communication with the client


## Client Information
Kyle Ingram - Competitive Soccer Coach
<br/>kyle.k.ingram@gmail.com
<br/>Affiliation: Mélina Rochon coaches with him. They are both coaches for the West Ottawa Soccer Club (WOSC). 
<br/><br/>Meetings with the client will take place in hybrid mode. Virtually on Zoom/Teams and in person.

## Objectives
### Benefits to the customer
There will be many user benefits to using our application. First, it will serve as a powerful tool for coaches to provide real-time feedback to players during soccer games. With just a few clicks, coaches will be able to efficiently record coaching points, making it far more user-friendly and cost-effective than other coaching tools that are expensive, complex, and require subscriptions. Additionally, it will eliminate the need for remembering or writing feedback on paper, simplifying the process of gathering insights for players. 
<br/><br/>
Secondly, the app will not require an external camera and will be able to connect seamlessly to multiple devices. By using a simple tripod, coaches will record games directly through the app on a phone or tablet. Furthermore, the application will integrate with mobile devices and an Apple Watch, making feedback more intuitive and easily accessible for players.
<br/><br/>
Lastly, the app will capture both audio coaching points and video footage, highlighting key moments automatically. These moments will begin a set number of seconds before and end a set number of seconds after the coach starts and stops recording, inspired by YouTube-style highlights. Additionally, key moments will be able to be filtered by player names, allowing players to review personalized feedback on their profiles at a later time.

### Key things to accomplish
Here is a list of key things to accomplish in order of priority:
* Frontend UI + Backend
* Voice Recording - Use of speech-to-text software
* An app that is compatible with IOS (iPhone + Apple Watch)
* Video Recording
* Key Frames Moments (video + audio recordings synched up together)
* Filters + Settings for the UI
* Coach and Player profiles

### Criteria for success
#### Project success criterias
An easy-to-use IOS application that is compatible with an Apple Watch. A coach can create an account and register his team(s) as well as his players. The app allows a recording session to be started (with video recording optional), where coaches can record coaching points from their watch/device. A collection of transcribed coaching points (with video attached optionally) is found at the end of the game. These coaching points are assigned to the player associated with the feedback. Coaches are able to send/share a transcript of the feedback through the application, or through other communication methods. A player is able to create an account to see his personal feedback. The application is available in the app store, free of charge (for now).
#### Personal success criterias
Throughout the capstone project, we will maintain regular communication with our client., holding weekly meetings and check-ins. Feedback will be gathered and integrated into our process. A meeting workbook will be updated weekly to track progress on meetings and our work. We are dedicated to keeping our wiki up to date and adhering to our schedule. By the end of the SEG 4910/4911 course, we aim to demonstrate efficient coding skills in the languages used for this project, effectively explain our application, and reflect on valuable lessons learned from our experiences.

## Expected/Anticipated Architecture
#### IOS and Dependant Watch OS Application
* SwiftUI and UIKit for the UI
* Possibly SwitchData
* Possibly C & C++ Languages
#### Server and Database
* Unsure for now. We will discuss this during our first meeting with the TA and provide an update thereafter. 
* Optional: Xcode Cloud and CloudKit to save local data

## Anticipated Risks
Risks we anticipate during this project include software and AI difficulties, WatchOS compatibility challenges, material and tool unavailability or costliness, platform synchronization problems and deployment issues. 
<br/><br/>
Firstly, we will need to use text-to-speech software and possibly AI, and might get inexact results from it. We are dedicated to doing everything we can to ensure the transcript or other generated data is accurate and useful. 
<br/><br/>
Another risk that we anticipate is that making our IOS application available on a Watch OS might be challenging. By using integrated Apple tools, we are hoping that it will make the process easier. As our goal is to have a fully functional application on both IOS and Watch OS devices by the end of December 2025, we are committed to making both work properly. 
<br/><br/>
Next, since we envision a fully functioning application to be used by the public, we might need to procure some extra material to ensure proper data safety and performance. Many of the tools, materials and web servers on the internet are costly, which might be an issue in the next few months. However, we are dedicated to developing a professional-grade application despite the cost of the equipment, whether we use it or not. 
<br/><br/>
Furthermore, not everyone on the team has a Macbook. Therefore, this might complicate things, as software and tools might not always be compatible with specific operating systems. To do so, a virtual machine will be downloaded on the Windows PC, which will be used to develop the IOS application as our code editor requires MacOS. There is a risk that this becomes difficult and time-consuming, but we have tools at hand that will help synchronize our devices.
<br/><br/>
Finally, we are developing an IOS application and are inexperienced in this aspect. It is possible we encounter problems when it comes time to deploy our application to the App Store. However, we will take the necessary steps to ensure our application is fully functional and ready to be used by the public by the end of December 2025. 

## Legal and Social Issues
Here are some of the few legal and social issues that we may encounter during the development of our application or post-deployment:
* Security and Data Privacy (emails, names, video footage, etc.)
* Copyrights (Brand name, Materials and tools used, etc.)
* Social Issues (Cyber-Bullying, discriminatory comments, etc.)
* Property Rights (Team logos, player images, match footage without permission)
* Licensing (e.g. scores and statistics)
* Third-party Services Violations

## Initial Plans for First Release
We will develop our application by iteration, using Agile as our development model. We will do sprints of 2 weeks in length, ensuring we get our work done and progress well!
<br/><br/>
By the end of the winter semester, we expect to be done with the user interface and local database integration, as well as implementing the voice-to-text functionality. Next, coach and players' profiles will be added. If time permits, we will start the video footage architecture. 
<br/><br/>
The fall semester, we will mainly be perfecting and refining our work and doing thorough testing. We will ensure that the video footage functionality is finished and add the option to reply to a coaching point (footage sent to the player from the coach). The functional database will be completed. If time permits, we will add extra functionalities to perfect our application. You may find a list of these ideas below. 
<br/><br/>
Here’s the link to our up to date [progress calendar](https://docs.google.com/spreadsheets/d/1TlsZFeizyludfOE0fNt_GYr6_eiEs3U6bqNwhi4r7sg/edit?usp=sharing ).   
<br/>
Link to the [requirements table](https://docs.google.com/spreadsheets/d/1CJLT4SDs5RpLbq5pJTH5_5ZhLUJabJ3lFq47XQgImNg/edit?usp=sharing ) (will be updated when necessary)

## Tool Setup
* Xcode as the code editor. It will be used for development and testing
* For Windows PC, use of Oracle VirtualBox to access MacOS
* Personal iPhones and Apple Watches for testing purposes. Simulators on XCode will also be used for testing
* Programming languages and required libraries/APIs
* Git and Github for version control system 
* Google Drive to store all the necessary documents for this project
* Teams and Zoom for client and team meetings
* Other. 


## Optional Functionalities
Here is a list of some ideas that could be implemented if time permits:
* Statistics filtered by AI on the player’s profile (comments good/not, analyze…)
* Compatible with other non-apple devices (Android…)
* Multi-sport use (integrate hockey, basketball, etc.) 
* Allow a player to respond in a comment section to a coaching point
* Team Chat to share insights between the team
* Game Schedule Planner
* Parents portal
* Player of the match selection + celebration email
