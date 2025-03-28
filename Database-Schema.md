# **UML Diagram**
![GameFrameUML_whitebackground drawio](https://github.com/user-attachments/assets/8731c6cb-37a9-4636-9cb1-31f7c37cac11)

# **Database Tables based on UML**
## **Users Table**
Stores **coaches and players** information.

| Column Name     | Type           | Description                            |
|-----------------|----------------|----------------------------------------|
| `id`            | UUID (PK)      | Unique identifier of the document.     |
| `user_id`       | UUID (PK)      | References Authentication(user_uid)    |
| `email`         | string         | Email address                          | 
| `firstName`     | string         | First name                             |
| `lastName`      | string         | Last name                              |
| `date_of_birth` | timestamp      | Date of birth                          |
| `phone`         | string         | Phone number                           |
| `country`       | string         | Country of residence                   |
| `user_type`     | UserRoleEnum   | User's role (`Coach` or `Player`)      |
| `date_created`  | timestamp      | Timestamp of when the user was created |

---

## **Authentication Table**
Stores **authentication credentials** for users.   
**Note**: This table can be seen under the Authentication tab

| Column Name  | Type            | Description                                   |
|--------------|-----------------|-----------------------------------------------|
| `user_uid`   | UUID (PK, FK)   | Unique user identifier                        |
| `email`      | string          | Unique email address for login                |
| `password`   | string          | Hashed password                               |
| `photo_URL`  | string?         | Profile photo (Optional)                      |
| `created`    | timestamp       | Timestamp of when the user was created        |
| `signed_in`  | timestamp       | Timestamp of when the user was last signed in |

---

## **Coach Table**
Stores **coaches' information**.

| Column Name      | Type            | Description                                                                          |
|------------------|-----------------|--------------------------------------------------------------------------------------|
| `id`             | UUID (PK, FK)   | Unique identifier of the document                                                    |
| `coach_id`       | UUID (PK, FK)   | References `Users(user_id)`                                                          |
| `teams_coaching` | Array[UUID]?    | Array of strings that references Team(team_id) e.g.[`teamId1`, `teamId2`] (Optional) |

---

## **Player Table**
Stores **player-specific attributes**.

| Column Name       | Type          | Description                                                                            |
|-------------------|---------------|----------------------------------------------------------------------------------------|
| `id`              | UUID (PK, FK) | Unique identifier of the document                                                      |
| `player_id`       | UUID (PK, FK) | References `Users(user_id)` (Optional: only generated when player creates its account) |
| `jersey_num`      | number        | Player's jersey number                                                                 |
| `nickname`        | string?       | Player's nickname (Optional)                                                           |
| `gender`          | GenderEnum?   | Player's gender (`Female`, `Male`, `Other`) (Optional)                                 |
| `profile_picture` | string?       | Url to the player's profile picture (Optional)                                         |
| `guardian_name`   | string?       | Guardian Name (Optional)                                                               |
| `guardian_email`  | string?       | Guardian Email (Optional)                                                              |
| `guardian_phone`  | string?       | Guardian Phone Number (Optional)                                                       |
| `teams_enrolled`  | Array[UUID]   | Array of strings that references Team(team_id) e.g.[`teamId1`, `teamId2`]              |


---

## **Team Table**
Stores **team information**.

| Column Name   | Type            | Description                                               |
|---------------|-----------------|-----------------------------------------------------------|
| `id`          | UUID (PK)       | Unique identifier of the document                         |
| `team_id`     | UUID (PK)       | Unique identifier for the team                            |
| `name`        | string          | Team name                                                 |
| `nickname`    | string          | Team nickname                                             |
| `sport`       | string          | Type of sport                                             |
| `logo_url`    | string?         | Logo image URL (Optional)                                 |
| `colour`      | string?         | Team colour (Optional)                                    |
| `gender`      | GenderEnum      | Team gender category (`Female`, `Male`, `Mixed`, `Other`) |
| `age_grp`     | string          | Age group                                                 |
| `access_code` | string (Unique) | Access code to join the team                              |
| `coaches`     | [UUID]          | List of Coach(coach_id) that coaches the team             |
| `players`     | [UUID]?         | List of Player(player_id) on the team (Optional)          |
| `invites`     | [UUID]?         | List of player of type Invite(invite_id) (Optional)       |

---

## **TeamMembershipPlan**
Stores **membership plan for the team**
| Column Name       | Type           | Description                                  |
|-------------------|----------------|----------------------------------------------|
| `id`              | UUID (FK)      | Unique identifier of the document            |
| `team_id`         | UUID (FK)      | References `Team(team_id)`                   |
| `date_added`      | timestamp      | Date the membership was added                |
| `membership_type` | MembershipEnum | Membership level (`Free`, `Plus`, `Premium`) |
| `added_by`        | UUID (FK)      | References `Coach(coach_id`                  |

---

## **Game Table**
Stores **game details**.

| Column Name               | Type         | Description                                                |
|---------------------------|-------------|-------------------------------------------------------------|
| `game_id`                 | UUID (PK)   | Unique identifier for the game and document                 |
| `title`                   | string      | Game title                                                  |
| `duration`                | int         | Game duration (in seconds)                                  |
| `location`                | string?     | Where the game was played (Optional)                        |
| `scheduled_time_reminder` | int         | Scheduled time to get a reminder before a game (in minutes) |
| `start_time`              | timestamp?  | Starting time of the game (Optional)                        |
| `time_before_feedback`    | int         | Time allowed before the start of a feedback (in seconds)    |
| `time_after_feedback`     | int         | Time allowed after the end of a feedback (in seconds)       |
| `recording_reminder`      | boolean     | Reminder for recording                                      |
| `team_id`                 | UUID (FK)   | References `Team(team_id)`                                  |

---

## **FullGameVideoRecording Table**
Stores **full-game video recordings**.

| Column Name             | Type              | Description                                        |
|-------------------------|-------------------|----------------------------------------------------|
| `id`                    | UUID (PK)         | Unique identifier for the document                 |
| `fg_video_recording_id` | UUID (PK)         | Unique identifier for the recording                |
| `game_id`               | UUID (FK, UNIQUE) | References `Game(id)`                              |
| `uploaded_by`           | UUID (FK)         | References `Users(id)`                             |
| `file_url`              | string            | Url that references the location of the video file |
| `start_time`            | timestamp         | Start time of the recording                        |
| `end_time`              | timestamp         | End time of the recording                          |
| `team_id`               | UUID              | References `Team(team_id)`                         |

---

## **KeyMoment Table**
Stores **highlighted moments** from games.

| Column Name     | Type       | Description                                                               |
|-----------------|------------|---------------------------------------------------------------------------|
| `key_moment_id` | UUID (PK)  | Unique identifier for the key moment                                      |
| `full_game_id`  | UUID (PK)? | References `FullGameVideoRecording(id)` (Optional)                        |
| `game_id`       | UUID (FK)  | References `Game(game_id)`                                                |
| `uploaded_by`   | UUID (FK)  | References `Coach(coach_id)`                                              |
| `audio_url`     | string?    | Url that references the location of the audio voice commentary (Optional) |
| `frame_start`   | timestamp  | Start time where the transcription start                                  |
| `frame_end`     | timestamp  | End time where the transcription ends                                     |

---

## **Transcript Table**
Stores **transcriptions of key moments**.

| Column Name     | Type           | Description                                     |
|-----------------|----------------|-------------------------------------------------|
| `transcript_id` | UUID (PK)      | Unique identifier for transcript                |
| `key_moment_id` | UUID (FK)      | References `KeyMoment(key_moment_id)`           |
| `transcript`    | string         | Transcript content                              |
| `language`      | LanguageEnum   | Language of transcript (only `English` for now) |
| `generated_by`. | TranscriptEnum | How it was generated (`Auto` or `Manual`)       |
| `confidence`    | number         | Confidence score for auto-generated transcripts |
| `game_id`       | string         | Confidence score for auto-generated transcripts |

---

## **Invite Table**
Stores **player invites** when a coach creates a player manually.

| Column Name        | Type       | Description                                              |
|--------------------|------------|----------------------------------------------------------|
| `id`               | UUID (PK)  | Unique identifier for invite                             |
| `user_doc_id`      | UUID (FK)  | References `User(id)`                                    |
| `player_doc_id`    | string     | References `Player(id)`                                  |
| `email`            | string     | Email address of the new player                          |
| `status`           | StatusEnum | Status of the player's profile (`Pending` or `Accepted`) |
| `date_invite_sent` | timestamp  | Timestamp of when the invite was sent                    |
| `date_accepted`    | timestamp? | Timestamp of when the player accepted the offer          |
| `team_id`          | UUID (FK)  | References `Team(team_id)`                               |

---

## **Comment Table**
Stores **comments on key moments**.

| Column Name     | Type      | Description                             |
|-----------------|-----------|-----------------------------------------|
| `commend_id`    | UUID (PK) | Unique identifier for the comment       |
| `key_moment_id` | UUID (FK) | References `KeyMoment(key_moment_id)`   |
| `game_id`       | UUID (FK) | References `Game(game_id)`              |
| `transcript_id` | UUID (FK) | References `Transcript(transcript_id)`  |
| `uploaded_by`   | UUID (FK) | References `User(user_id)`              |
| `comment`       | string    | Text content of the comment             |
| `created_at`    | timestamp | Timestamp of when the comment was added |
