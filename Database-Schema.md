# **UML Diagram**
![GameFrameUML_whitebackground drawio](https://github.com/user-attachments/assets/8731c6cb-37a9-4636-9cb1-31f7c37cac11)

# **Database Tables based on UML**
## **Users Table**
Stores **coaches and players**.

| Column Name    | Type            | Description                      |
|---------------|----------------|----------------------------------|
| `id`          | UUID (PK)       | Unique identifier for the user  |
| `firstName`   | string          | First name                      |
| `lastName`    | string          | Last name                       |
| `dateOfBirth` | timestamp       | Date of birth                   |
| `phoneNumber` | string          | Contact number                  |
| `country`     | string          | Country of residence            |
| `role`        | UserRoleEnum    | User's role (`Coach` or `Player`) |

---

## **UserLoginInfo Table**
Stores **authentication credentials** for users.

| Column Name   | Type            | Description                      |
|--------------|----------------|----------------------------------|
| `userId`     | UUID (PK, FK)   | References `Users(id)`          |
| `email`      | string          | Unique email for login          |
| `password`   | string          | Hashed password                 |
| `photoURL`   | string          | Profile photo                   |

---

## **Coach Table**
Stores **coaches' information**.

| Column Name      | Type                    | Description                      |
|-----------------|------------------------|----------------------------------|
| `id`           | UUID (PK, FK)           | References `Users(id)`          |
| `teamsCoaching` | Array[string]         | [`teamId1`, `teamId2`]         |


---

## **Player Table**
Stores **player-specific attributes**.

| Column Name     | Type         | Description                          |
|---------------|-------------|--------------------------------------|
| `id`         | UUID (PK, FK) | References `Users(id)`              |
| `jerseyNum`  | number       | Player's jersey number               |
| `nickname`   | string       | Nickname                             |
| `gender`     | GenderEnum   | Player's gender (`Female`, `Male`, `Other`) |
| `guardianName` | string       | Parent/Guardian Name                 |
| `guardianEmail` | string       | Guardian Email                      |
| `guardianPhone` | string       | Guardian Phone Number               |
| `teamsEnrolled` | Array[string]         | [`teamId1`, `teamId2`]         |


---

## **Team Table**
Stores **team information**.

| Column Name    | Type         | Description                      |
|--------------|-------------|----------------------------------|
| `id`        | UUID (PK)   | Unique identifier for the team  |
| `name`      | string      | Team name                     |
| `sport`     | string      | Type of sport                 |
| `logoURL`   | string      | Logo image URL                |
| `colour`    | string      | Team color                    |
| `gender`    | GenderEnum  | Team gender category (`Female`, `Male`) |
| `ageGrp` | string | Age group                     |
| `accessCode` | string (Unique) | Code to join team |
| `coaches` | [String] | List of coach_id that coaches the team |
| `players` | [String]? | List of players on the team |

---

## **TeamMembershipPlan**
Stores **membership plan for the team**
| Column Name  | Type       | Description                    |
|-------------|-----------|--------------------------------|
| `teamId`    | UUID (FK) | References `Team(id)`          |
| `dateAdded` | timestamp | Date the membership was added  |
| `membershipType` | MembershipEnum         | Membership level (`Free`, `Plus`, `Premium`) |
| `creditCardInfo` | Map(string, string(12-19), timestamp, int(3)) | {`nameOnCard`: string, `cardNumber`: string, `expirationDate`: timestamp, `cvc`: int(3)} |

---

## **Coach-Team (Many-to-Many)**
Stores **coaches assigned to teams**.

| Column Name  | Type       | Description                    |
|-------------|-----------|--------------------------------|
| `coachId`   | UUID (FK) | References `Coach(id)`         |
| `teamId`    | UUID (FK) | References `Team(id)`          |

---

## **Player-Team (Many-to-Many)**
Stores **players assigned to teams**.

| Column Name  | Type       | Description                    |
|-------------|-----------|--------------------------------|
| `playerId`  | UUID (FK) | References `Player(id)`        |
| `teamId`    | UUID (FK) | References `Team(id)`          |

---

## **Game Table**
Stores **game details**.

| Column Name         | Type         | Description                         |
|-------------------|-------------|-------------------------------------|
| `id`             | UUID (PK)   | Unique identifier for the game    |
| `title`          | string      | Game title                        |
| `duration`       | timestamp   | Game duration                     |
| `location`       | string      | Where the game was played         |
| `startTime`      | timestamp   | Actual game start time            |
| `timeBeforeFeedback` | timestamp | Time before feedback is allowed |
| `timeAfterFeedback` | timestamp | Time after feedback is allowed |
| `recordingReminder` | boolean    | Reminder for recording            |
| `scheduledTimeReminder`  | timestamp   | Scheduled recording game time recording              |
| `teamId`         | UUID (FK)   | References `Team(id)`             |

---

## **FullGameVideoRecording Table**
Stores **full-game video recordings**.

| Column Name   | Type       | Description                                |
|--------------|-----------|--------------------------------------------|
| `id`         | UUID (PK) | Unique identifier for the recording        |
| `gameId`     | UUID (FK, UNIQUE) | References `Game(id)`       |
| `uploadedBy` | UUID (FK) | References `Users(id)`                     |
| `fileURL`    | string    | Storage location of the video file         |
| `startTime`  | timestamp | Actual start time of the recording         |
| `duration`   | number    | Duration of the full game video            |

---

## **KeyMoment Table**
Stores **highlighted moments** from games.

| Column Name   | Type       | Description                                  |
|--------------|-----------|----------------------------------------------|
| `id`         | UUID (PK) | Unique identifier for the key moment        |
| `fullGameId` | UUID (FK) | References `FullGameVideoRecording(id)`     |
| `gameId`     | UUID (FK) | References `Game(id)`                       |
| `uploadedBy` | UUID (FK) | References `Users(id)`                      |
| `audioURL`   | string    | Optional voice commentary                   |
| `startTime`  | timestamp | Start time (in full game recording)         |
| `endTime`    | timestamp | End time (in full game recording)           |

---

## **Comment Table**
Stores **comments on key moments**.

| Column Name   | Type       | Description                     |
|--------------|-----------|---------------------------------|
| `id`         | UUID (PK) | Unique identifier for the comment |
| `keyMomentId` | UUID (FK) | References `KeyMoment(id)`    |
| `uploadedBy` | UUID (FK) | References `Users(id)`         |
| `comment`    | string    | Text content of the comment    |
| `createdAt`  | timestamp | Timestamp of the comment       |

---

## **Transcript Table**
Stores **transcriptions of key moments**.

| Column Name   | Type        | Description                       |
|--------------|------------|----------------------------------|
| `id`         | UUID (PK)  | Unique identifier for transcript |
| `keyMomentId` | UUID (FK) | References `KeyMoment(id)`      |
| `transcript` | string     | Transcript content              |
| `language`   | LanguageEnum | Language of transcript (only `English` for now) |
| `generatedBy` | TranscriptEnum | How it was generated (`Auto` or `Manual`) |
| `confidence` | number     | Confidence score for auto-generated transcripts |




## Example of hierarchy
`
Teams
* Games
* * FullGameVideoRecording (video)
* * * KeyMoments
* * Transcript (audio)
* * Comments 
* * * transcriptId? 
* * * keyMomentsId?
`

