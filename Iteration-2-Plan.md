## Goal
The objective of this iteration is to improve the navigation and page layout, and add an end date for voting on a poll.
Another objective is to externalize configuration data for security and portability.
## Features
* Visitors can only vote on poll questions that are open for voting during the polling period.
* Visitors are unable to view or vote on unpublished poll questions.
* Visitors can't navigates to the polls detail page for a poll when voting is not allowed, redirect them to the polls index page and show an error message.
## Acceptance Criteria
* All unit tests are pass.
* All of the navigation links operate properly.
* Visitors will not be able to vote in the poll after the deadline.