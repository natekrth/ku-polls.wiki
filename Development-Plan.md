The application will be implemented in 3 iterations. Each iteration has a duration of 1 week.

## Timeline

|Iteration |Features                                  |
|-----|-----------------------------------------------|
| 1   | Display a list of poll questions |
|     | Visitor can select a poll and submit vote for a choice. His | 
|     | vote is added to the total.                   |
|     | Visitor can see total votes for each choice in a poll |
|     | A Poll has a start date & is visible only on and after this date |
|     | Administrator can add or modify poll questions and choices |
| 2   | A Poll has an end date. No voting allowed after the end date. |
|     | Question has methods for is_published and can_vote with unit tests. |
|     | Navigation: user can return to polls list screen from any page or view results w/o voting. |
|     | Navigation: user can go directly to poll results page from the polls index. |
|     | If user enters URL of a poll not yet published then redirect him to polls list page. |
|     | Separate sensitive configuration data from code. |
|     | Automate running of unit tests. |
|     | Add code coverage to measure how well unit tests cover our code. |
|     | Improve formatting of poll detail and poll results page. Layout things in columns. | 
| 3   | User must authenticate (login) in order to vote. | 
|     | Unauthenticated users cannot vote, and poll detail page has a link to login page. | 
|     | Each user has only one vote per poll question. |
|     | A user can change his previous vote while a poll is open. |
|     | Provide instructions for installing and running application. | 
|     | Provide sample data for polls, and instructions how to import it. |

