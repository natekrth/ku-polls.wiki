## Goal
The Goal of Iteration 2 are to enhance navigation and page layout, add poll's end date, and add better methods in views that can easily query each poll by method instead of testing attributes directly. Implement externalize configuration data for security and portability and Automate running of unit tests.

## Features
1. Poll questions can add specify end date (no end date means poll can be vote anytime).
2. Able to check each poll question is available to vote and check if poll is published.
3. Redirect user to index page and show error massage if user go to the detail page when voting is not allowed.
4. Redirect user from base URL of the website to the polls index page (Prevent Page not found).
5. User can view poll result without voting.
6. Enhance navigation between pages.
7. Only Admin can externalize configuration data.

## Milestone
1. Each Poll has an end date. No voting allowed after end date.
2. Application have good navigation between pages.
3. Application have good layout of poll detail and poll result page.

## Tasks
All tasks are recorded on [Project Board for Iteration 2](https://github.com/users/natekrth/projects/1/views/3).

## Evaluation Criteria
1. Pass all tests.
2. Perfect navigation between pages.
3. User not allowed to reach voting page after the end date (Redirect and Error massage is shown).
4. User can view result of each poll at anytime.
5. Improvement of User Interface can be seen.
6. Iteration2 branch is deployable