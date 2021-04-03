This page contains current projects user stories and their validation.


**1.	As an admin, I want to have a log in option for the admin at the top right corner, so that only I can access the information/contents of the quiz. (Daniils)**
```
Given Admin is on the websites main page
When Admin presses the log in button on the website 
Then Log in window pop-up shows up
When Admin Puts login credentials
Then Admins gets logged in to the system

When log in button on the main website page does not work 
Then show 404 error to the admin.
```
**2.	As an admin, I want to have an admin panel, so that I could control the contents of the quiz to my need. (Daniils)**

```
Given Admin has logged in to the system
When Admin is logged in to the system 
Then show the admin panel of the quiz 
When admin panel does not load up
Then show 404 screen or ‘’panel not found error’’ 
```

**3.	As an admin, I want to be able to edit an image for the student type, so I can keep the website student type images updated to their relevant results. (Boris)**
```
Given Admin is on the admin panel and a student type image is no longer appropriate.
When Admin clicks edit button next to that image
Then Image update page shows up
When Admin upload updated image and presses the submit button
Then The image is updated and can be seen on the admin panel.
When edit button next to an image did not work.
Then Log an error and show Error screen.
When button to submit update does not work.
Then Log and show the user what’s wrong with the update or show Error screen.
```

**4.	As an admin, I want to be able to delete a student type image, so when its subsequent result isn’t in the quiz anymore, I can easily remove it. (Boris)**

```
Given Admin is on the admin panel and a student type image is no longer needed anymore.
When Admin clicks delete button next to that image
Then Confirm delete pop-up shows up
When Admin presses the submit button to delete
Then The image is removed from the quiz and admin panel.
When delete button next to an image did not work.
Then Log an error and show Error screen.
When button to submit deletion of the image did not work.
Then Log and show the user what’s wrong with the deletion or show Error screen.
```
5.	As an admin, I want to be able to add a student type image, so that I could assign new image to the new result of the quiz. (Boris)
```
Given Admin is on the admin panel and a new student type image is needed because of new result.
When Admin clicks add new image button
Then Add image page shows up. 
When Admin uploads an new image and presses the submit button
Then The image is added to the quiz.
When Add image button did not work.
Then Log an error and show Error screen.
When button to submit adding of the new image did not work.
Then Log and show the user what’s wrong with the adding or show Error screen.
```
**6.	As an admin, I want for me to be able to add new questions to the quiz, so that quiz would be filled with more relevant and newer questions. (Daniils)**
```
Given Admin is on the admin panel and a new question for the quiz is needed.
When Admin clicks add new question button 
Then Add question page shows up. 
When Admin writes new question and presses the submit button
Then The question is added to the system.
When Add question button did not work.
Then Log an error and show Error screen.
When button to submit adding of the new question did not work.
Then Log and show the user what’s wrong with the adding or show Error screen.
```
**7.	As an admin, I want for me to be possible to edit existing questions, so that questions are kept updated and spelt correctly. (Daniils)**
```
Given Admin is on the admin panel and a question is incorrect or has outdated information.
When Admin clicks edit button next to that question
Then question update page shows up
When Admin edits question and presses the submit button
Then The question is updated and can be seen on the admin panel.
When edit button next to a question did not work.
Then Log an error and show Error screen.
When button to submit update does not work.
Then Log and show the user what’s wrong with the update or show Error screen.
```
**8.	As an admin, I want to be able to delete questions with its following answers, so that irrelevant questions to the context of the quiz could be removed from quiz. (Daniils)**
```
Given Admin is on the admin panel and a question is no longer needed anymore or is irrelevant.
When Admin clicks delete button next to that question
Then Confirm delete pop-up shows up
When Admin presses the submit button to delete
Then The question is removed from the system
When delete button next to a question did not work.
Then Log an error and show Error screen.
When button to submit deletion of the question did not work.
Then Log and show the user what’s wrong with the deletion or show Error screen.
```
**9.	As a prospective student, I would like to have a retake button at the end of the quiz, so that I would not need to reload or go back to the other page manually. (Boris)**
```
Given prospective student is on the Result screen of the quiz
When student presses the retake button
Then pages reload and browser gets redirected to the 1. question
When the retake quiz button does not work.
Then show 404 screen
```
**10.	As a prospective student, I would like to have a page with all of the student types, so that I could know what outcomes I might get after taking the quiz. (Boris)**
```
Given prospective student is on the home page of the quiz
When student presses the button to the page of all student types
Then page loads with all the student types
When the button doesn’t work
Then show 404 screen
```
**11.	As an admin, I would like to have an online student type quiz, so that I could use it a tool for marketing and finding leads to the students. (Daniils)**
```
Given admin is on the admin panel
When student takes the quiz
Then he gets result and marketing team get the leads
When student can’t take quiz or has stopped doing it
Then log this accordance into the database, show 404 screen
```
**12.	As a prospective student, I want to return to the previously answered question button, so I can change my answer on a question. (Iosif)**
```
Given prospective student is on the question page and this is not the first question
When Student click the <back> button.
Then I go to the previous question.
When <back> button does not work
Then Show 404 screen or stay at current question
```
**13.	As a prospective student, I want to manage which cookies are enabled so that I can control my data and privacy. (Iosif)**
```
Given I am seeing a modal saying to accept cookies
When I click <accept custom cookies> button
Then Model expands, showing which cookie categories I can allow to use
When I choose wanted categories and click the accept button
Then Website can now use only the cookies I allow it to use.
```
**14.	As a prospective student, I want to see on which question I am right now, so I can know how many questions I have already answered. (Iosif)**
```
Given prospective student is on the question pages
When prospective student is looking at the question number (should be noticeable)
Then prospective student sees on which question he is
When question number cant be seen
Then write question number <unknown>
```
**15.	As an admin, in the admin panel I want to see the number of website visitors, so to make sure the ad campaign is working properly. (Kirill)**
```
Given Admin is on the admin panel and admin need to see website visitors
When Admin clicks on button to show website visitors.
Then Page with daily website visitors number shows up.
When button to show website visitors does not work.
Then Log an error and show the Error screen.
```
**16.	As an admin, in the admin panel I want to see the amount of the bounce rate traffic, so to be sure of the effectiveness of the advertising campaign. (Kirill)**
```
Given Admin is on the admin panel and admin need to see bounce traffic of the quiz.
When Admin clicks on button to show bounce traffic
Then Page with bounce traffic shows up
When button to show bounce traffic does not work
Then Log an error and show the Error screen.
```
**17.	 As a prospective student, I want to have a button that compiles all of my answers and result into an PDF file at the end of the quiz, so that I could download it and save it on my pc for later use. (Helvis)**
```
Given prospective student is at the result screen of the quiz.
When prospective student clicks button to compile in PDF file with answers.
Then a file begins to be download on the prospective students PC.
When a compile in PDF button does not work.
Then log an error and show to user that option is not available.
```
**18.	As a prospective student, I want to have a button at the end of the quiz, that shares my results to the available social media, so that I could share the result if the quiz to my friends and encourage them to play it to. (Helvis)**
```
Given prospective student is at the result screen of the quiz.
When prospective student clicks on one of the share to social media buttons.
Then student gets redirected to chosen social media site.
When student logs in to the social media.
Then prospective student post on social media the result of the quiz.
When share to social media buttons does not work.
Then show 404 screen with option to return to the result screen.
```
**19.	As a prospective student, I want to have a button at the main page of the website that’s start the quiz, so that I could find out what kind of student type I am. (Daniils)**
```
Given prospective student is at the main page of the quiz.
When prospective student presses the start quiz button.
Then prospective student gets redirect to the quizzes first question.
When start quiz button does not work.
Then show 404 screens.
```
**20.	As an admin, I would like to have a log out option from the admin panel at the top right corner, so that I could end my current working session. (Daniils)**
```
Given Admin is on the admin panel and wants to log out.
When admin presses the button to log out of the system.
Then admin get redirected to the main site and is logged out of the system.
When log out button does not work.
Show the error screen telling, can’t log out of the system.
```
**21.	As a prospective student, I want to have a dark mode button for the website in the navigations bar, so that I could view thew site with dark colours during the night.(Daniils)**
```
Given prospective student is anywhere on the site where you can see the nav bar.
When prospective student presses the dark mode button.
Then the whole system colours change to the dark version of the site.
When the dark mode button does not work.
Then throw a pop error, that says ‘the option is not available’.
```
**22.	As a prospective student I want to have a button that takes me to the HZ main website, so that I could continue on looking the opportunities to study at HZ. (Daniils)**
```
Given prospective student is anywhere on the site with the navigation bar 
When prospective student presses the logo of the HZ.
Then students get redirected to the main site of the HZ.
When the button to the HZ does not work
Then show the 404 error
```
**23.	As an admin, I want to have a website with imbedded google analytics services, so that I could monitor and see the users that have visited my website. (Kirill)**
```
Given admin is on the admin dashboard
When admin presses the analytics button.
Then admin gets redirected to a google analytics page where they can track traffic.
When the analytics button doesn’t work
Then show an error stating “this feature is not yet implemented”
```
**24.	As an admin, I want to have a function that hides admin log in from the users, so that I don’t get user that would try and log in to the system of the quiz. (Daniils)**
```
Given a user is anywhere on the site with the navigation bar 
When a user tries to log in.
Then they don’t get an option to log in as an admin.
When that function fails
Then the application’s security is compromised
```
**25.	As an admin, I want to have an option for the user to subscribe to the HZ newsletter at the end or the beginning of the quiz, so that marketing team could contact potential student and encourage them to study at HZ. (Helvis)**
```
Given a prospective student is on the last question of the quiz.
When they answer that question
Then they get a pop-up asking if they’d like to subscribe to HZ’s newsletter.
When the pop-up doesn’t show up
Then the user can’t subscribe to the newsletter
```
**26.	As an admin, I'd want to be able to edit an answer's coefficient, so I can manipulate the probability of a user getting a certain student type as a result, when they have picked that answer. (Deyan)**
```
Given an admin is editing an answer’s content.
When they click on “edit coefficient”.
Then they get a pop-up with an option to change the value of that answer’s coefficient and which student types it affects.
When the edit answer button doesn’t work
Then show an “feature not in order” pop-up error
```
**27.	As an admin, I'd want to be able to delete an answer's coefficient when it no longer makes sense given the available student types. (Deyan)**
```
Given an admin is editing an answer’s content.
When they click on “delete coefficient”.
Then the coefficient they’ve chosen to delete is detached and removed from that answer.
When them clicking that button doesn’t delete the coefficient
Then show a “feature not in order” pop-up error
```
**28.	As an admin, I'd want to be able to add a coefficient to an answer that dictates how more likely the user would be to get a certain student type as a result, if they've chosen said answer. (Deyan)**
```
Given an admin is editing an answer’s content.
When the click on “add coefficient”.
Then they get a pop-up with an option to add a coefficient to an answer and determine which student type would be affected by it.
When them clicking that button doesn’t give them the option to add a coefficient
Then show a “feature not in order” pop-up error 
```
