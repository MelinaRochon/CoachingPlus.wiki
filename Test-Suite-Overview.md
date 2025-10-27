# Test Suite Overview

This page documents the automated unit and UI tests for **GameFrame iOS**.  
It includes every tested module, a brief description of each test, and overall coverage.

---

## Test Coverage Summary

| Module | # of Tests | Coverage | Notes |
|:--|--:|:--:|:--|
| AuthenticationManagerTests | 16 | ✅ High | Strong coverage of all valid + invalid auth flows |
| CoachManagerTests | 7 | ✅ High | Core coach flows fully covered |
| CommentManagerTests | 5 | ✅ High | CRUD covered; no major gaps |
| FullGameVideoRecordingTests | 5 | 🟡 Medium | Add tests for corrupted/missing video files |
| GameFrameIOSTests | 1 | ✅ High | JSON loading utility (`testLoadUsersFromJSON`) |
| GameManagerTests | 11 | ✅ High | Game lifecycle + updates thoroughly tested |
| KeyMomentManagerTests | 11 | ✅ High | All key moment flows, feedback, audio & filtering covered |
| LocalInviteRepositoryTests | 6 | ✅ High | Full CRUD + invalid path handling |
| LocalTeamMembershipPlanRepositoryTests | 6 | 🟡 Medium | Could add negative tests for invalid DTO updates |
| PlayerManagerTests | 21 | ✅ High | Extensive coverage (player, guardian, teams, validation) |
| PlayerTeamInfoManagerTests | 1 | ⚪️ Low | Only “add” case tested; missing update/delete/invalid cases |
| TeamManagerTests | 28 | ✅ High | Most complete suite with extensive valid + invalid tests |
| TranscriptManagerTests | 12 | ✅ High | Full CRUD + invalid scenarios |
| UserManagerTests | 16 | ✅ High | Retrieval + update + invalid cases all covered |
| **UI Tests (3 suites)** | **9** | 🟠 Low–Medium | Launch, navigation, and pricing screen flows covered |

**Non-UI total:** **146** | **UI total:** **9** | **Grand total:** **155** |
**Overall coverage:** ✅ High (≈ 85 %)

---

## AuthenticationManagerTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testGetAuthenticatedUser() | Retrieves current authenticated user | ✅ |
| testAddNewUser() | Creates a new user successfully | ✅ |
| testSignOutUser() | Signs out current user | ✅ |
| testSignInUser() | Logs in with valid credentials | ✅ |
| testResetPassword() | Sends reset password email to valid user | ✅ |
| testUpdateEmail() | Updates a user's email | ✅ |
| testFindUserWithEmail() | Retrieves user by email | ✅ |
| testGetInvalidAuthenticatedUser() | Returns nil when no authenticated user | ✅ |
| testCreateUserWithInvalidEmail() | Prevents creating user with invalid email | ✅ |
| testCreateUserWithInvalidPwd() | Prevents creating user with invalid password | ✅ |
| testSignInUserWithInvalidEmail() | Rejects login with invalid email format | ✅ |
| testSignInUserWithInvalidPwd() | Rejects login with invalid password | ✅ |
| testResetPasswordWithInvalidEmail() | Rejects password reset for invalid email | ✅ |
| testResetPasswordWithInvalidNewPwd() | Rejects password reset if new password is invalid | ✅ |
| testUpdateEmailWithInvalidId() | Rejects email update if user ID doesn’t exist | ✅ |
| testUpdateEmailWithInvalidNewEmail() | Rejects email update if new email is invalid | ✅ |


---

## CoachManagerTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testAddNewCoach() | Adds a new coach | ✅ |
| testGetCoach() | Retrieves a coach by ID | ✅ |
| testAddTeamToCoach() | Assigns a team to a coach | ✅ |
| testRemoveTeamToCoach() | Removes a team from a coach | ✅ |
| testLoadTeamsCoaching() | Loads list of teams a coach is coaching | ✅ |
| testAllTeamsCoaching() | Retrieves all teams associated with a coach | ✅ |
| testGetInvalidCoach() | Returns nil for invalid coach ID | ✅ |

---

## CommentManagerTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testAddNewComment() | Adds comment | ✅ |
| testGetComment() | Retrieves comment | ✅ |
| testFilterByKeyMoment() | Filters by moment | ✅ |
| testFilterByTranscript() | Filters by transcript | ✅ |
| testRemoveComment() | Deletes comment | ✅ |

---

## FullGameVideoRecordingTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testGetFullGameVideoRecording() | Retrieves a full game video recording | ✅ |
| testGetFullGameVideoRecordingByGameId() | Retrieves recording by game ID | ✅ |
| testUpdateFullGameVideoRecordingPersists() | Ensures updates to the recording are saved | ✅ |
| testGetNonexistentReturnsNil() | Returns nil when recording does not exist | ✅ |
| testUpdateNonexistentDoesNotThrow() | Safely handles update attempt on nonexistent recording | ✅ |

---

## GameManagerTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testGetGame() | Retrieves a game | ✅ |
| testGetGameWithDocId() | Retrieves a game by document ID | ✅ |
| testDeleteAllGames() | Deletes all stored games | ✅ |
| testGetAllGames() | Retrieves all games | ✅ |
| testAddNewUnknownGame() | Adds a new game with generated ID | ✅ |
| testUpdateGameDurationUsingTeamDocId() | Updates game duration for a given team | ✅ |
| testUpdateGameTitle() | Updates the game title | ✅ |
| testUpdateScheduledGameSettings() | Updates scheduled game settings | ✅ |
| testDeleteGame() | Deletes a specific game | ✅ |
| testGetInvalidGame() | Returns nil for invalid game | ✅ |
| testGetGameWithInvalidDocId() | Returns nil for invalid document ID | ✅ |

---

## KeyMomentManagerTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testGetKeyMoment() | Retrieves a single key moment | ✅ |
| testAssignPlayerToKeyMomentsForEntireTeam() | Assigns a player to all key moments for a team | ✅ |
| testGetKeyMomentWithDocId() | Retrieves a key moment by document ID | ✅ |
| testGetAudioUrl() | Retrieves the audio URL for a key moment | ✅ |
| testGetAllKeyMoments() | Retrieves all key moments | ✅ |
| testGetAllKeyMomentsWithTeamDocId() | Retrieves all key moments for a specific team | ✅ |
| testAddNewKeyMoment() | Adds a new key moment | ✅ |
| testRemoveKeyMoment() | Removes a key moment | ✅ |
| testAddPlayerToFeedbackFor() | Adds a player to feedback for a key moment | ✅ |
| testDeleteAllKeyMoments() | Deletes all key moments | ✅ |
| testUpdateFeedbackFor() | Updates feedback for a key moment | ✅ |


---

## LocalInviteRepositoryTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testCreateNewInviteAndGetById() | Creates a new invite and retrieves it by ID | ✅ |
| testGetInviteByEmailAndTeamId() | Retrieves an invite using email + team ID | ✅ |
| testGetInviteByPlayerDocIdAndTeamId() | Retrieves an invite using player ID + team ID | ✅ |
| testUpdateInviteStatus() | Updates the status of an invite | ✅ |
| testDeleteInvite() | Deletes an invite | ✅ |
| testDeleteNonexistentInvite() | Safely handles deleting an invite that does not exist | ✅ |

---

## LocalTeamMembershipPlanRepositoryTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testAddAndGetMembershipPlan() | Adds a new membership plan and retrieves it | ✅ |
| testGetAllMembershipPlansFiltersByTeam() | Retrieves all membership plans filtered by team ID | ✅ |
| testUpdateMembershipPlanPersistsChanges() | Ensures updates to a membership plan are saved | ✅ |
| testRemoveMembershipPlan() | Removes a membership plan | ✅ |
| testUpdateNonexistentPlanDoesNotCrash() | Safely handles updating a non-existent plan | ✅ |
| testRemoveNonexistentPlanDoesNotCrash() | Safely handles removing a non-existent plan | ✅ |

---

## PlayerManagerTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testAddPlayer() | Adds a new player | ✅ |
| testGetPlayer() | Retrieves a player by ID | ✅ |
| testFindPlayerWithId() | Finds a player by ID | ✅ |
| testUpdateGuardianName() | Updates a player's guardian name | ✅ |
| testRemoveGuardianInfo() | Removes guardian info from a player | ✅ |
| testAddTeamToPlayer() | Adds a team to a player's enrolled list | ✅ |
| testRemoveTeamFromPlayer() | Removes a team from a player's enrolled list | ✅ |
| testRemoveTeamFromPlayerWithTeamDocId() | Removes a team using the team document ID | ✅ |
| testRemoveGuardianInfoName() | Removes guardian name | ✅ |
| testRemoveGuardianInfoEmail() | Removes guardian email | ✅ |
| testRemoveGuardianInfoPhone() | Removes guardian phone | ✅ |
| testUpdatePlayerInfo() | Updates player's basic information | ✅ |
| testUpdatePlayerSetting() | Updates player's settings | ✅ |
| testUpdatePlayerJerseyAndNickname() | Updates jersey number and nickname | ✅ |
| testUpdatedPlayerId() | Ensures updated player keeps same ID | ✅ |
| testGetTeamsEnrolled() | Retrieves list of teams a player is enrolled in | ✅ |
| testGetAllTeamsEnrolled() | Retrieves all enrolled teams for all players | ✅ |
| testPlayerIsEnrolledToTeam() | Checks if a player is enrolled to a team | ✅ |
| testFindPlayerWithInvalidId() | Returns nil for invalid player ID | ✅ |
| testRemoveInvalidTeamFromPlayer() | Safely handles removing an invalid team | ✅ |
| testPlayerNotEnrolledToTeam() | Returns false if player is not enrolled in a team | ✅ |

---
## PlayerTeamInfoManagerTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testAddNewPlayerTeamInfo() | Creates a new PlayerTeamInfo entry and verifies it’s persisted | ✅ |


---

## TeamManagerTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testGetTeam() | Retrieves a team | ✅ |
| testGetAllTeams() | Retrieves all teams | ✅ |
| testGetTeamWithDocId() | Retrieves a team by document ID | ✅ |
| testGetTeamsWithCoach() | Retrieves teams coached by a specific coach | ✅ |
| testGetTeamWithAccessCode() | Retrieves a team using an access code | ✅ |
| testGetTeamName() | Gets a team’s name | ✅ |
| testAddPlayerToTeam() | Adds a player to a team | ✅ |
| testIsPlayerOnTeam_true() | Confirms a player is on a team | ✅ |
| testIsPlayerOnTeam_false() | Confirms a player is not on a team | ✅ |
| testGetTeamRosterLength() | Returns the roster size for a team | ✅ |
| testRemovePlayerFromTeam() | Removes a player from a team | ✅ |
| testAddCoachToTeam() | Adds a coach to a team | ✅ |
| testAddInviteToTeam() | Adds an invite to a team | ✅ |
| testGetInviteDocIdOfPlayerAndTeam() | Retrieves invite doc ID for a player + team | ✅ |
| testRemoveInviteFromTeam() | Removes an invite from a team | ✅ |
| testRemoveCoachFromTeam() | Removes a coach from a team | ✅ |
| testAddNewTeam() | Creates a new team | ✅ |
| testTeamExists() | Checks if a team exists | ✅ |
| testTeamDoesNotExists() | Confirms a team does not exist | ✅ |
| testUpdateTeamSettings() | Updates team settings | ✅ |
| testDeleteTeam() | Deletes a team | ✅ |
| testGetInvalidTeam() | Returns nil for an invalid team | ✅ |
| testGetAllTeamsWithInvalidTeam() | Handles invalid team when fetching all teams | ✅ |
| testGetTeamsWithInvalidCoach() | Handles invalid coach when fetching teams | ✅ |
| testGetTeamWithInvalidAccessCode() | Handles invalid access code | ✅ |
| testRemoveInvalidPlayerFromTeam() | Safely handles removing an invalid player | ✅ |
| testGetInviteDocIdOfInvalidPlayerAndTeam() | Handles invalid player + team when fetching invite ID | ✅ |
| testRemoveInvalidInviteFromTeam() | Safely handles removing an invalid invite | ✅ |

---

## TranscriptManagerTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testGetTranscript() | Retrieves a transcript | ✅ |
| testGetAllTranscripts() | Retrieves all transcripts | ✅ |
| testGetTranscriptsPreviewWithDocId() | Retrieves transcript preview by document ID | ✅ |
| testGetAllTranscriptsWithDocId() | Retrieves all transcripts for a given document ID | ✅ |
| testAddNewTranscript() | Adds a new transcript | ✅ |
| testDeleteTranscript() | Deletes a specific transcript | ✅ |
| testDeleteAllTranscripts() | Deletes all transcripts | ✅ |
| testUpdateTranscript() | Updates a transcript | ✅ |
| testGetInvalidTranscript() | Returns nil for invalid transcript ID | ✅ |
| testGetAllInvalidTranscripts() | Safely handles fetching all transcripts when invalid | ✅ |
| testGetInvalidTranscriptsPreviewWithDocId() | Handles invalid transcript preview fetch by ID | ✅ |
| testGetAllInvalidTranscriptsWithDocId() | Handles invalid fetch for all transcripts by ID | ✅ |


---

## UserManagerTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testAddUser() | Adds a new user | ✅ |
| testGetValidUserType() | Retrieves a valid user type | ✅ |
| testGetUser() | Retrieves a user by ID | ✅ |
| testGetUserWithDocId() | Retrieves a user by document ID | ✅ |
| testGetUserWithEmail() | Retrieves a user by email | ✅ |
| testUpdatedCoachProfile() | Updates a coach’s profile | ✅ |
| testUpdateCoachSettings() | Updates coach-specific settings | ✅ |
| testFindUserWithId() | Finds a user with a valid ID | ✅ |
| testUpdatedUserDTO() | Updates a user’s DTO | ✅ |
| testUpdatedUserDoB() | Updates a user’s date of birth | ✅ |
| testUpdateUserSettings() | Updates general user settings | ✅ |
| testGetInvalidUserType() | Handles invalid user type requests | ✅ |
| testGetInvalidUser() | Returns nil for invalid user | ✅ |
| testGetUserWithInvalidDocId() | Returns nil for invalid document ID | ✅ |
| testGetUserWithInvalidEmail() | Returns nil for invalid email | ✅ |
| testFindUserWithInvalidId() | Returns nil for invalid user ID | ✅ |


---

## UI Tests

### GameFrameIOSUITests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testExample() | Sample template UI test (default) | ✅ |
| testLaunchPerformance() | Measures app launch performance | ✅ |

### GameFrameIOSUITestsLaunchTests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testLaunch() | Confirms app launches successfully | ✅ |

### LaunchPageUITests

| Test Name | Purpose | Result |
|:--|:--|:--:|
| testLaunchScreenAppearsOnLaunch() | Validates the launch screen is displayed on app start | ✅ |
| testHowWeRollScreenAppearsOnTap() | Ensures tapping continues to “How We Roll” screen | ✅ |
| testPricingScreenAppearsOnTap() | Ensures user can navigate to the pricing screen | ✅ |
| testPricingPlanFree() | Displays the Free pricing tier | ✅ |
| testPricingPlanPlus() | Displays the Plus pricing tier | ✅ |
| testPricingPlanPremium() | Displays the Premium pricing tier | ✅ |


---
