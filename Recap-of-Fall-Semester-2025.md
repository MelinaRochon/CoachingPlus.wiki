## Meeting notes
**With the team**: an average of 6 hours per week.

**With the client**: Total of 3 hours via Google meet and an in-person meetup to test our product. We also sent a demo video at the halfway point of the semester for more client feedback.

**With the TAs**: Had meetings every two weeks with Kamran Gholizadeh Hamlabadi—a total of 5 times, lasting about 10 minutes each time. 


## Contribution from each member
Below are the main contribution from each member. For a more in-depth explanation, please view our [Task Tracking Calander](https://docs.google.com/spreadsheets/d/1TlsZFeizyludfOE0fNt_GYr6_eiEs3U6bqNwhi4r7sg/edit?usp=sharing).

### Mélina
- Implemented the WatchOS app and connectivity with the IOS app
- Added the audio + video components
- Created the key moments
- Created buckets on the database to storage audio and video files
- Added and updated UI/UX functionalities (edit, save, create)
- Updated database schema for playerTeamInfo, invites and players
- Updated UI for better user experience and for IOS 26 compatibility
- Implemented the speech-to-text functionality and added AI compatibility
- Removed all the singletons and replaced them with a dependency injection 
- Implemented test cases

### Caterina
- Implemented test cases
- Implemented Recent Activity tab with new notification indicator
- Added ability to add comments on key moments views and transcript views
- Added comment reply availability
- Implemented comments notification and read status
- Updated database schema for notifications, comments and player’s team info
- Fixed bugs, linked pages and added and updated UI/UX functionalities
- Updated wiki after every sprint

## Work completed to date
As of December 6th, 2025, we have successfully completed a functional IOS GameFrame application and its companion WatchOS application. The platform supports two user roles: coaches and players, each with distinct capabilities. Here are their main respective functionalities:

### Coach Features
Coaches have access to a full suite of team and game management tools:

**Profile Management**
- View and edit their personal profile

**Team Management**
- Create, edit, or delete teams
- Add or remove players (either existing players or new players via invitations)

**Game Management**
- Create scheduled games or start an instantaneous game
- View, edit, or delete past games
- View upcoming scheduled games
- Watch full game recordings (when recorded a game using the “Video” method)

**Feedback Tools**
- View, edit, or delete audio transcripts and key moments
- Assign feedback to specific players or to the entire team
- Add and reply to comments on feedback entries

**Roster Tools**
- Access full team rosters and edit player details (jersey number, nickname, guardian information, etc.)

**Notifications**
- View recent activity or updates related to team interactions

### Player Features
Players can engage with team information, game details, and assigned feedback:

**Profile Management**
- View and edit their personal profile

**Team Access**
- View their team, teammates, and team details

**Game Access**
- View upcoming scheduled games, past games, and detailed game pages
- Watch full game recordings when available

**Feedback Access**
- View assigned audio transcripts and key moments (respecting confidentiality rules)
- Add and reply to comments on feedback directed to them or to the team

**Notifications**
- See updates related specifically to their interactions and assigned feedback

### Game Recording Settings 
As for game recording, they can only be recorded from the coach interface. There are two ways of starting a game recording: 
- Start recording from a scheduled game, or
- Start a new instantaneous game

Below are the key differences between the two options. 

**Scheduled game** 
- Custom game title
- Select the respective team
- Add an optional location for the game
- Select a start time and a game duration
- Adjustable feedback context settings (default: 10 seconds before + 10 seconds after each feedback)
- Optional reminder before the game
- Choose the recording method Video or Audio

**Instantaneous game**
- Game title is by default set to “Unknown Game”
- Can select the respective team
- No location is added
- The game’s start time and duration are automatically set by app (not editable)
- The feedback settings are set to default values (10 seconds before/after)
- No reminder option
- Choose the recording method: Video or Audio

### Recording Methods
Coaches must choose a recording method for each game:

**Video Recording**
- Records the full game as a video.
- Allows recording audio feedback during the game.
- Enables creation of key moments (video clips tied to timestamps).
- Players can view both transcripts and key moments.

**Audio Recording**
- No video footage is captured.
- Only audio feedback is recorded.
- Players can view audio transcripts, but key moments are unavailable.

**Apple Watch Integration** <br/>
For both recording methods, coaches may optionally record audio feedback using a paired Apple Watch running the GameFrame watchOS app.


### Feedback Types
As for feedback, the application supports two formats: key moments and transcripts. Both are fully implemented. 
<br/>Below are the main features of both types. 

**Transcripts (Audio Only)**
- Based solely on audio feedback.
- User can listen to the audio.
- Automatically transcribed into text.
- Coach can assign the transcript to specific players.
- Players and coaches can add and reply to comments.

**Key Moments (Audio + Video)**
- Audio feedback linked to the video footage at the exact timestamp.
- Includes a few seconds before and after to give context to the viewer.
- Automatically transcribed into text.
- Coach can assign the key moment to specific players.
- Players and coaches can comment and reply.

To respect player confidentiality, players can only see feedback directly assigned to them, or assigned to the entire team. 

## Challenges encountered and resolved
Throughout the fall semester, we faced several technical and project-management challenges. Below is a summary of the issues and how we addressed them.

### 1. **Testing on Physical Devices (Bundle ID Conflicts)** <br/>
We initially had trouble running the app on real devices because we were sharing the same bundle identifier during development.

**Resolution:**
Each team member created a unique bundle ID (e.g., com.melina.GameFrameIOS and com.caterina.GameFrameIOS), which allowed us to successfully deploy to our physical iPhones.

### 2. **Apple Watch Compatibility and Connectivity Issues**
At the start, our version of Xcode did not support the latest watchOS (26.0), preventing proper communication between the iPhone and Apple Watch. Even after updating, the devices still weren’t syncing.

**Resolution:**
- Updated Xcode to a compatible version.
- Added the required frameworks and libraries to both the iOS and watchOS targets.
- Tested using a manually paired physical iPhone and Apple Watch to verify device-to-device communication.

### 3. **Transferring Audio Files from Watch to Phone**
The Apple Watch wasn’t reliably transferring recorded audio files to the iPhone, and files risked being deleted before transfer.

**Resolution:**
- Implemented a background listener on the iPhone to detect incoming files.
- Temporarily stored audio files locally on the Watch until transfer was confirmed.
- Ensured files were automatically uploaded to the server once received by the iPhone.

### 4. **Video Recording and Multi-Audio Compatibility**
Recording video at the same time as multiple audio clips caused compatibility and storage challenges.

**Resolution:**
- Chose to temporarily store all audio and video files locally on the device during recording.
- Uploaded audio files to the server one by one during the game.
- Uploaded the full video file only after the game ended, which improved reliability and reduced processing load.

### 5. **Xcode and Git Repository Issues**
We experienced issues viewing local changes in Xcode; the IDE appeared to be pointing to the wrong directory within the Git repository.

**Resolution:**
- Updated Xcode to the latest version.
- Added a .gitignore file to clean up problematic system-generated files.
- Avoided using Xcode’s preview feature, which was interfering with file paths at the time.

### 6. **Client Communication and Timeline Expectations**
Our client initially believed the project was only one semester long and was surprised when we requested feedback early in September. 

**Resolution:**
We clarified the year-long nature of the capstone and communicated with him when necessary. Ultimately, he became enthusiastic about the project and impressed with our progress.

### 7. **Deployment Scope Change**
We originally planned to submit the app to the App Store during the capstone year, but the scope of features grew significantly.

**Resolution:**
We prioritized completing all key functionalities first. Because we intend to continue developing GameFrame beyond the academic year, deployment is now planned for next year once the app is production-ready.

### 8. **Overuse of Singletons and Architectural Rework**
Many core objects were implemented as singletons, which made testing and scaling difficult. <br/>

**Resolution:**
- Refactored the architecture to replace singletons with a global app-state class.
- Injected this state into child views using dependency injection.
- This improved testability, modularity, and long-term maintainability.


## Updates to Original Proposal
- We were not able to complete the deployment phase as originally planned. Instead, we prioritized implementing all core functionalities and ensuring the product was stable and high-quality. Deployment is now planned for 2026.
- At the proposal stage, we were unsure which backend solution to use and initially suggested CloudKit. We ultimately chose Firebase for both data storage (Firestore) and file storage (audio and video).
- Our current iOS and watchOS UI does not fully match the early Figma prototypes. During development, we made iterative design changes to better support functionality and usability. UI improvements are planned for future updates.
- We originally intended for coaches to manually enter their team’s roster for each game. To reduce unnecessary workload, we changed this approach: All players linked to a team are automatically included in every new game, and the coach can view the roster without re-entering information.
- Instead of showing feedback per player directly on a player profile (as stated in the proposal), we implemented a filtering system that allows coaches to view only the key moments or transcripts associated with a specific player.
- We did not implement external sharing/sending of feedback due to time constraints. This remains a planned future enhancement.


## Documents created
[Project Calendar](https://docs.google.com/spreadsheets/d/1TlsZFeizyludfOE0fNt_GYr6_eiEs3U6bqNwhi4r7sg/edit?usp=sharing)   
[Figma](https://www.figma.com/proto/MBkmZgCyCSmgIrTXSMx1rM/Untitled?node-id=0-1&t=hA0sr0YLeuzUn1sK-1)   
[Requirements list](https://docs.google.com/spreadsheets/d/1CJLT4SDs5RpLbq5pJTH5_5ZhLUJabJ3lFq47XQgImNg/edit?usp=sharing)   
[Final presentation - Fall 2025](https://docs.google.com/presentation/d/1ZbeXSmxv8n1R07vbVgrX0FlF677P5G7EKzfFT2lm2Ug/edit?usp=sharing)   
[Final Demo](https://drive.google.com/file/d/17-Jb03w2Al4Fsr6x1njmx1EPHQgpCvAe/view?usp=sharing)   
[Database schema](https://drive.google.com/file/d/1mxy6GDN8p0g3LNVczYMOt0-c2c5M4O0S/view?usp=sharing)   
Firebase data available on request. Please contact members.   

## Final achievements
Over the course of two semesters, we accomplished a substantial number of technical and design milestones that resulted in a fully functional, multi-platform coaching tool. Our major achievements include:

### **1. Fully Functional Multi-Platform Application**
- Developed a complete iOS application and a companion watchOS application.
- Implemented seamless communication between iPhone and Apple Watch for synchronized audio recordings.

### **2. Robust User System**
- Designed and implemented role-based access for coaches and players with distinct interfaces and permissions.
- Built full authentication and account management workflows.

### **3. Complete Team & Game Management System**
- Implemented creation, editing, and deletion of teams.
- Designed a full player management system: adding/removing players, updating profiles, inviting new users.
- Built a full game scheduling system and instantaneous game start system, with all required metadata.

### **4. Advanced Recording Capabilities**
- Integrated real-time video recording and audio recording, both independently and simultaneously.
- Built intelligent feedback capture using:
  - Audio-only transcripts
  - Key moments with synchronized video footage
- Added Apple Watch support for remote audio feedback capture.

### **5. AI-Assisted Voice-to-Text Pipeline**
- Implemented reliable automatic speech-to-text transcription for all audio feedback.
- Ensured transcripts sync correctly with timestamps and video segments.

### **6. Sophisticated Feedback System**
- Built full support for:
  - Audio transcripts
  - Key moments with contextual video clips
- Allowed coaches to assign feedback to specific players or teams.
- Developed a commenting and reply system for collaborative communication between players and coaches.

### **7. Efficient Cloud Architecture & Data Management**
- Designed and implemented scalable storage using:
  - Firebase Firestore for structured data
  - Firebase Storage for audio/video files
- Implemented efficient file structuring, linking, and retrieval (e.g., storing audio under `audio/{gameId}/{playerId}`).

### **8. Notification System**
- Built and integrated a notification system for both coaches and players, ensuring timely updates about new feedback, team changes, and game activity.

### **9. Clean UI/UX and Smooth User Flow**
- Designed modern, intuitive interfaces using SwiftUI.
- Implemented clear navigation flows for both coaches and players.
- Prioritized simplicity for complex workflows like game recording and feedback review.

### **10. High-Level Software Engineering Practices**
- Designed and documented a complete UML class diagram and system architecture.
- Improved maintainability through enhanced patterns such as dependency injection.
- Collaborated effectively using GitHub, version control, and project management tools.

## Deployment and Handover Plan
Our plan is to keep working on the product until we reach a point where all our minor issues are resolved and where all the clients functionality requests have been added or deemed not right for our product. We plan on working on perfecting our application, making it fully functional, secure and free of major bugs. We could then enroll in the Apple Developer Program and obtain a paid Apple Developer account, which would allow us to access external services such as out-of-app notifications and emails. Once services and certificates are configured, and extensive testing has been done, we would be ready to configure our App Store listing, upload our app build and submit for an Apple App Review, before deploying and sharing with our clients! We plan on owning our application until an exciting offer or contract comes along.

## Lessons Learned
- During our capstone semesters, we learned to document every single issue we came across. Before, we would often forget about important bugs to fix while working on different parts of the application, only to notice them in unfortunate moments. Now, we use a task tracker and are able to keep track of every issue from its discovery to its remediation. 
- We also learned to test everything. We only started creating test cases in our second semester, but those were incredibly useful to determine which functionality needed to be worked on. 
- We learned that a good code organization is the best base for steady progress on a project. We started with building the necessary functions, which served as building blocks for our next additions to the application. 
- No using the Preview mode on Xcode, as there’s currently a documented bug introduced by Apple, as it was causing weird behaviors with our git repo and not wanted behavior on Xcode. 
- It is not easy to code an application for Apple products, especially a WatchOS app that is synced to an IOS app, as there are multiple factors to take in considerations (connectivity, messages handling and files transfers, error handling, etc). Besides, security is really essential on an IOS app, which means our app needs to follow specific robust guidelines. 
- Lastly, while comparing with other teams, we realized how important having a passionate client was to the overall success of our project. We were lucky that our client was very interested and excited about our ideas from the beginning, and that they helped bring new perspectives to the table. 
