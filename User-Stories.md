# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, first name, last name, birthday, a preferred password, and upload a display picture on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Tasks

### Create Day Entries

* As a logged in user, I want to be able to create entries for each day.
  * When I'm on the `/daily` page:
    * I can add my mood for the day, add an image that represents my day, and add a journal entry describing my day.

### Viewing Day Entries

* As a logged in user, I want to be able to view my entries.
  * When I'm on the `/daily` page:
    * I can view the entries that I have made on that day.

### Updating Day Entries

* As a logged in user, I want to be able to edit my Mood by clicking an Edit button associated with the Mood anywhere that the Mood appears.
  * When I'm on the `/daily` page:
    * I can click on a new mood to make permanent changes to Moods I have posted.
      * So that when I realize that my overall mood for the day has changed, I can change it.
  * When I'm on the `/monthly` page:
    * I can click on the Mood icon and be redirected to the day page to edit my mood.

* As a logged in user, I want to be able to edit my daily image by clicking an Edit button associated with the daily image anywhere that the daily image appears
  * When I'm on the `/daily` page:
    * I can click "Edit" to make permanent changes to daily image I have posted.
      * So that when I feel that another image is a better description of my day, I can change it.
  * When I'm on the `/month` page:
    * I can click on the Mood icon and be redirected to the day page to edit my daily image.

* As a logged in user, I want to be able to edit my daily journal entry by clicking an Edit button associated with the daily journal entry anywhere that the daily journal entry appears
  * When I'm on the `/daily` page:
    * I can click "Edit" to make permanent changes to journal entry I have posted.
      * So that I can add on to my journal entry as my day progresses.
  * When I'm on the `/month` page:
    * I can click on the Mood icon and be redirected to the day page to edit my daily journal entry.

### Deleting Day Entries

* As a logged in user, I want to be able to delete my Day Entries by clicking a Delete button associated with the Mood, Daily Image, or Daily Journal Entry anywhere they appear.
  * When I'm on the `/daily` page:
    * I can click "Delete" to permanently delete a Mood I have posted.
      * So that if I decide I don't want to include a Mood for the day, then I can delete it.
    * I can click "Delete" to permanently delete a Daily Image I have posted.
      * So that if I decide I don't want to include a Daily Image for the day, then I can delete it.
    * I can click "Delete" to permanently delete a Daily Journal Entry I have posted.
      * So that if I decide I don't want to include a Daily Journal Entry for the day, then I can delete it.

## Tasks
### Create tasks

* As a logged in user, I want to be able to create a to-do list for each day.
  * When I'm on the `/tasks` page:
    * I can add create to-do list items sorted by category.
* As a logged in user, I want to be able to create habits
  * When I'm on the `/task` page:
    * I can add create habit tracker items sorted by category.

### Viewing Tasks

* As a logged in user, I want to be able to view my Tasks.
  * When I'm on the `/tasks` page:
    * I can view all my habits and also view the to-do list items that I have made for that day.

### Updating Tasks

* As a logged in user, I want to be able to edit my Habits and To-Do List Items by clicking an Edit button associated with the Habit and To-Do List Items anywhere that the Habit and To-Do List Items appear.
  * When I'm on the `/tasks` page:
    * I can click "Edit" to make permanent changes to Habits.
      * So that I can rename them as I see fit.
  * When I'm on the `/tasks` page:
    * I can click "Edit" to make permanent changes to To-Do List Items.
      * So that I can edit them as needed.

### Deleting Tasks

* As a logged in user, I want to be able to delete my Habits and To-Do List Items by clicking a Delete button associated with the Habit or To-Do List Item.
  * When I'm on the `/tasks` page:
    * I can click "Delete" to permanently delete a Habit.
      * So that if I decide I don't want to continue with a habit, then I can delete it.
    * I can click "Delete" to permanently delete a To-Do List Item.
      * So that if I decide I don't need a To-Do List Item, then I can delete it.
