## **Users Table**
Stores general information about **coaches and players**.
 
| Column Name  | Type         | Description                          |
|-------------|-------------|--------------------------------------|
| `id`        | UUID (PK)    | Unique identifier for the user      |
| `first_name` | VARCHAR(255) | First name                          |
| `last_name`  | VARCHAR(255) | Last name                           |
| `email`      | VARCHAR(255) | User's email                        |
| `password`   | VARCHAR(255) | Hashed password                     |
| `role`      | ENUM('COACH', 'PLAYER') | Defines if user is a coach or player |
| `created_at` | TIMESTAMP   | When the user was created          |
 
🔹 **Relationships:**  
- Coaches and players are connected to teams **via join tables**.
 
---
 
## **Teams Table**
Stores teams.
 
| Column Name  | Type       | Description                      |
|-------------|-----------|----------------------------------|
| `id`        | UUID (PK) | Unique identifier for the team  |
| `name`      | VARCHAR(255) | Team name                   |
| `created_at` | TIMESTAMP | When the team was created      |
 
🔹 **Relationships:**  
- Teams are connected to **coaches** and **players** via join tables.
 
---
 
## **Coach_Team Table**
Links **coaches** to their **teams** (Many-to-Many).
 
| Column Name  | Type       | Description                        |
|-------------|-----------|------------------------------------|
| `coach_id`  | UUID (FK) | References the **coach** (User)   |
| `team_id`   | UUID (FK) | References the **team**           |
| `created_at` | TIMESTAMP | When the relation was created    |
 
🔹 **Relationships:**  
- A **coach** can manage multiple **teams**.
- A **team** can have multiple **coaches**.
 
---
 
## **Player_Team Table**
Links **players** to their **teams** (Many-to-Many).
 
| Column Name  | Type       | Description                        |
|-------------|-----------|------------------------------------|
| `player_id` | UUID (FK) | References the **player** (User)  |
| `team_id`   | UUID (FK) | References the **team**           |
| `created_at` | TIMESTAMP | When the relation was created    |
 
🔹 **Relationships:**  
- A **player** can be in multiple **teams**.
- A **team** can have multiple **players**.
 
---
 
## **Games Table**
Stores game details.
 
| Column Name  | Type       | Description                      |
|-------------|-----------|----------------------------------|
| `id`        | UUID (PK) | Unique identifier for the game  |
| `team_id`   | UUID (FK) | References the **team**         |
| `opponent`  | VARCHAR(255) | Opponent's team name         |
| `date`      | DATE      | Date of the game               |
| `location`  | VARCHAR(255) | Where the game was played  |
| `created_at` | TIMESTAMP  | When the record was created   |
 
🔹 **Relationships:**  
- A **game** is linked to one **team**.
 
---
 
## **Recordings Table**
Stores **video footage** of games.
 
| Column Name   | Type       | Description                                |
|--------------|-----------|--------------------------------------------|
| `id`         | UUID (PK) | Unique identifier for the recording        |
| `game_id`    | UUID (FK) | References the **game**                    |
| `uploaded_by`| UUID (FK) | References the **user** (coach/player)     |
| `file_url`   | TEXT      | Storage location of the video file         |
| `duration`   | INT       | Duration of the recording in seconds       |
| `created_at` | TIMESTAMP  | When the video was uploaded               |
 
🔹 **Relationships:**  
- Each **recording** belongs to a **game**.
 
---
 
## **Commentary Table**
Stores **coaches' comments** on specific parts of a recording.
 
| Column Name   | Type       | Description                              |
|--------------|-----------|------------------------------------------|
| `id`         | UUID (PK) | Unique identifier for the comment       |
| `recording_id` | UUID (FK) | References the **recording**           |
| `coach_id`   | UUID (FK) | References the **coach** who commented  |
| `timestamp`  | INT       | Time in seconds where the comment is made |
| `comment`    | TEXT      | The actual comment                      |
| `created_at` | TIMESTAMP  | When the comment was added              |
 
🔹 **Relationships:**  
- A **coach** can leave multiple comments on a **recording**.
 
---
 
## **👍 Likes & Reactions Table** *(Optional)*
Allows **players and coaches** to react to **comments or recordings**.
 
| Column Name  | Type       | Description                        |
|-------------|-----------|------------------------------------|
| `id`        | UUID (PK) | Unique identifier                 |
| `user_id`   | UUID (FK) | References the **user**           |
| `type`      | ENUM('LIKE', 'DISLIKE') | Type of reaction  |
| `target_type` | ENUM('COMMENT', 'RECORDING') | What was reacted to |
| `target_id` | UUID (FK) | References the **comment or recording** |
| `created_at` | TIMESTAMP  | When the reaction was made       |
 
🔹 **Relationships:**  
- Users can react to **comments** and **recordings**.
 
---
 
## **Entity Relationships**
- **Users → Coach_Team** (Many-to-Many): Coaches manage multiple teams.
- **Users → Player_Team** (Many-to-Many): Players belong to multiple teams.
- **Games → Teams** (Many-to-One): Each game belongs to a team.
- **Recordings → Games** (Many-to-One): Each game can have multiple recordings.
- **Commentary → Recordings** (Many-to-One): Coaches add comments to recordings.
- **Player Performances → Games, Users** (Many-to-One, Many-to-One): Coaches review players.
 