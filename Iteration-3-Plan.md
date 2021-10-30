## Goal
Add user authentication and allow each user only 1 vote per poll. User authentication will be done using boring old username-password authorization, which Django calls “ModelBackend”.
## Features
* Only an authenticated user can submit a vote.
* Anyone can view the list of polls or poll results (same as before).
* A user can change his vote on a poll, and his new vote replaces his old vote. He can only change his vote during a poll’s voting period.
* If a user selects a poll he already voted for, the of choices shows his previous vote.
## Acceptance Criteria
* login/logout messages include the user’s IP address.
* An authenticated user can vote on polls, but an unauthenticated user can't vote on a poll.
* Visitors can see a list of poll.