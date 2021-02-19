## Login

As an **unauthorized user**, I want to **be able to login to the website via
a form**, so that I can **access my private information**. While not logged in, I should be able to still search and view posts.

### Questions

- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- What happens if the user doesn't exist yet?
  - login form will fail and throw an error.
- What happens if the user enters the wrong password?
  - login form will fail and throw an error.

### Acceptance Criteria

1. **Given** that I'm a logged-out user and
   - **When** I'm on the `/login` route
   - **Then** there will be a login form with an email and password field and a
     "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password
   combination and press Enter or press the "Login" button
   - **Then** I will see an error with the form.
3. **When** I try to fill out the form with an email that doesn't exist in the
   system and press Enter or press the "Login" button
   - **Then** I will see an error with the form.
4. **When** I try to fill out the form with a valid email and password and press
   press Enter or press the "Login" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a logged-in user
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in
6. **Given** that I am a logged-out user
   - **When** I try to navigate to the homepage at the `/` route
   - **Then** I can still search and view posts without being able to claim them.


## Signup

As an **unauthorized user**, I want to **be able to sign up for the website
via a signup form**, so that I can **access Community Table**.

### Questions

- Will the user enter a username and an email address to signup?
  - User will set a username and enter their email address.
- Will we confirm their password during signup?
  - Yes
- What routes should we use for signup?
  - We'll use `/signup`
- Where should the user be redirected after signup?
  - After signing up they should be redirected to the landing page
- What happens if the user with the username or email already exists?
 - An error will appear on the form indicating those credentials are in use.
- What happens if the user enters the wrong password confirmation?
  - An error will appear on the form indicating the password confirmation didn't match the set password.

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
   - **When** I'm on the `/signup` route
   - **Then** there will be a signup form with an email, username, and password
     field and a "Sign Up" button to submit the form.
2. **When** I try to fill out the form with an email or username that already
   exists with a valid password and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `User with that email or username already exists.`
3. **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
   - **Then** I will be redirected to the homepage at the `/` route.
4. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in

## Demo User

As a **first-time user who just wants to demo Community Table**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access GoodCooks without having to go through
the trouble of creating a new account**.

### Questions
- Will you need any personal information
  - No, the demo user button will act without any specific data

### Acceptance Criteria
1. **Given** That I'm an unauthorized user
**When** I click on the demo user button
**Then** I should be able to view and use the site using the Demo User credentials

## Logout

As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.

### Questions
- Will the button be available in the navbar
  - Yes
- When the user logs out, where will they be directed?
  - Back to the landing page at `/`

### Acceptance Criteria
1. **Given** That I am a logged in user
**When** I click the logout button
**Then** I will be redirected back to the home page and my credentials won't be in use anymore

## Landing Page
As a **logged out user**, I want to **navigate to the landing page**, so that I can **view the signup and login buttons, read the about section, and view the map that displays what resources are around my area**.

### Questions
- What will the user see when navigating to the page?
  - The user will see a navbar which includes the sign up and login buttons. Beneath the bar will be the about the website section and the map showing different resources available. The user will also see recently added resources.
- What will the map display for the user?
  - The map will display resources available in their area.
- What options will the map have for the user?
  - The map can filter out resources by type and date
- What happens when the user clicks on the resource?
  - The user will be navigated to the resource detail page.

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
   - **When** I navigate to the home page
   - **Then** I will see a login button, a sign up button, and a map with resources in an area near me.
2. **When** I click to filter the map based on resources
   - **Then** the map will update based on the filter.
3. **When** I click on a resource on the map
   - **Then** then I will be redirected to the resource detail page.

As a **logged in user**, I want to **navigate to the landing page**, so that I can **view the map with resources around me and recently added resources**.

### Questions
- What will the user see when navigating to the page?
  - The user will see a navbar which has links around the website and a log out button.
- What will the map display for the user?
  - The map will display resources available in their area.
- What options will the map have for the user?
  - The map can filter out resources by type and date.
- What happens when the user clicks on the resource?
  - The user will be navigated to the individual resource page.

### Acceptance Criteria

1. **Given** that I'm a user who is logged in
   - **When** I navigate to the home page
   - **Then** I will see a navbar with links, a map with resources, and a list of resources recently added.
2. **When** I click to filter the map based on resources
   - **Then** the map will update based on the filter.
3. **When** I click on a resource on the map
   - **Then** then I will be redirected to the login/sign up page.

## Post a resource
As a user, I want to be able to post a resource for the community.

### Questions
- Will the the user need to be logged in to see their resource?
  - No, but will not be able to claim
- Will there be a limit to how many resources a user can post?
  -  No.
- How can a user post a resource?
  - The user will enter a name, description, image, quantity, quantity, location, (and a start and end time if applicable) and will have a form that a logged in user can then claim the resource.

### Acceptance Criteria

1. **Given** that I'm a **logged-in user**, and
   - **When** I'm on the  route `/`
   - **Then** there will be a button to post a resource

## Delete resource
As a **logged-in user**, I want to be able to delete a resource I posted.

### Questions
- What routes should use to post resources?
  - '/resources'
- What routes should use to get a resource?
  - '/resources/:id'
- What routes should use to delete a resource?
  - '/resources/:id'


### Acceptance Criteria

1. **Given** that I'm a user who is logged in and
   - **When** I'm on the  route `GET /resources/:id`
   - **Then** there will be a button to delete the resource

## Create a Rating

As a **logged-in user**, I want to **create a rating via a form at the bottom of the
recipe page**, so that I can **tell others my thoughts on the recipe**.

### Questions

- Will the user need to provide a star rating and a text rating?
  - No. Only a star rating is required. The user may leave the text field blank.
- How can a user leave a rating?
  - The user can leave just a star rating by clicking the stars below each recipe, or leave a full review.

### Acceptance Criteria

1. **Given** that I'm a user who is logged in and
   - **When** I'm on the `/recipes/:id` route
   - **Then** there will be five empty stars to give a rating and/or a button to submit a full review.
2. **When** I try to leave a review without providing a star rating
   - **Then** at the top of the form, I will see a red message
     `A star rating is required to submit a rating.`
3. **Given** that I have already left a review on a recipe
    **When** I try to update the review and
    **When** I am on the `/recipes/:id/ratings`
      - **Then** I will see an edit button that reads
        `Edit your rating.`

## Edit a Rating

As a **logged-in user**, I want to **be able to edit my own rating that I created
and show others that I edited it**, so that I can **better convey my thoughts
and let others know that my thoughts may have changed**.

As a **logged-in user**, I want to **see if ratings that other users made have
been edited**, so that I can **see if there was a difference in their original
rating**.

  ### Questions

  - What if the user already has a review written?
    - A user can update their star rating and written review.
  - What if the user has a star rating but no text rating?
    - A user may update their rating, which includes adding text.
  - What is the user deletes all their text?
    - A user can remove their text review
  - What if a user wants to remove their star rating?
    - A star rating is required; if the user wants to remove the star rating they must
      delete their rating entirely.

  ### Acceptance Criteria

    1. **Given** that I'm a user who is logged in and
      - **When** I'm on the `/recipes/:id/ratings` route
      - **Then** there will be my previous star rating displayed under the recipe.
    2. **When** I try to change my star rating on the recipe
      - **Then** I will see the star rating change in the UI as I hover
          over the new score and
        **Then** I will see a success message
        `Star rating updated.`
    3. **Given** that I have already left a review on a recipe
        **When** I am on the `/recipes/:id` or `/profile/ratings`
        **When** I want to edit my rating
          - **Then** I will see an edit button that reads
            `Edit your rating.`
    4. **Given** that I have already left a review on a recipe
        **When** I am on the `/recipes/:id` or `/profile/ratings`
        **When** I have submitted my updated rating
          - **Then** I will see my rating successfully updated with an edited flag and the message
            `Rating sucessfully updated.` or an `error`

## Delete a Rating

As a **logged-in user**, I want to **be able to delete my own rating**, so that I
can **retract my thoughts from the rest of the users so none of the users in
GoodCooks can see it anymore, including myself**.

 ### Questions

  - What if a user wants to remove only their star rating?
    - A star rating is required; if the user wants to remove the star rating they must
      delete their rating entirely.
  - Is this action recoverable?
    - No, this action is permanent, and the

## Save a Recipe to a Cupboard

As a **logged-in user**, I want to **be able to like a recipe**, so that I
can **convey my appreciation for a recipe to all other users**.

...Questions and Acceptance Criteria

## Move a Recipe to another Cupboard

As a **logged-in user**, I want to **be able to like a recipe**, so that I
can **convey my appreciation for a recipe to all other users**.

...Questions and Acceptance Criteria

## Favorite a Recipe

As a **logged-in user**, I want to **mark a recipe as favorite**, so that I
can **mark this as a good recipe and one to use at a later date**.

- What happens when the user clicks the favorite button?
  - The recipe is marked as a favorite and saved in the `saved` cupboard
- What happens if the recipe is already in the `saved` cupboard?
  - The recipe is updated to show favorited as true


## Unfavorite a Recipe

As a **logged-in user**, I want to **be unfavorite a recipe**, so that I
can **retract my appreciation for a recipe and no longer see the recipe listed under my favorites cupboard**.

### Questions

- What if the user unfavorites a recipe that is saved in another cupboard?
  - The user can still view the unfavorited recipe in those cupboards.
- What if the user wants to re-add the recipe to favorites?
  - The button changes to mark the recipe as a favorite again after unfavorite is clicked.
- What is the user unfavorites all their recipes?
  - The user's favorited cupboard will be empty.

### Acceptance Criteria

1. **Given** that I'm a user who is logged in and
    - **When** I'm on the `/cupboards/favorited` route
    - **Then** there will be a button to unfavorite the recipe next to each recipe.
    - **When** I try to unfavorit the recipe
    - **Then** I will see the unfavorite button change back to mark as favorite.
3. **Given** that I have deleted all recipes from the favorited cupboard and navigate back to it
    - **When** I am on the `/cupboards/favorited`
    - **Then** I will see a message that states to favorite recipes to add to this cupboard.

## User Profile Page

As a **logged-in user**, I want to **be able to see all the recipes that I
created**, so that I can **browse through all my thoughts I shared with the
other users on GoodCooks**.


### Questions

- What will the user have access to from his homepage?
  - The user will see his cupboards, a few random random recipes to try, and other cooking related news.
- What cupboards will the user see?
  - The user will have links to the 4 default cupboards: all saved recipes, cooked recipes, uncooked recipes, and favorited recipes.
- What recipes will the user see upon logging in?
  - The user will see 4 random recipes to try out when logging in. These change upon refresh.
- What if the user wants to logout?
  - The user will have a logout button on the navbar should they wish to log out.
- What route is the homepage using?
  - The homepage uses the '/' root directory. If the user is not logged in then this will just contain the random recipes to try withou the ability to add them to cupboards or rate.

### Acceptance Criteria

1. **Given** that I'm a logged-in user and
   - **When** I'm on the `/` route
   - **Then** I will see all my cupboards, recipes, and cooking news.
2. **When** I click on any of my cupboard links
   - **Then** I will be sent to the corresponding `/cupboards` route.
3. **When** I view the recipes section of the home page
   - **Then** I will see 4 random recipes with the ability to go to their page, save them, or rate them.
4. **When** I click on the logout button
   - **Then** I will be logged out and shown the homepage again without the welcome user message and access to cupboards or rating/saving recipes.


## Claim a Resource
As a **logged in user**, I want to **claim a resource**, so that I can **mark a resource as one I want to pick up**.

### Questions
- Where will the user be able to claim a resource?
  - The user will claim a resource after navigating to the resource details page.
- How will the user claim a resource?
  - The user will fill out the claim resource form. The claim resource form will ask for how to contact the user and the quantity of the resource if applicable.
- What happens when the form is submitted?
  - An email is sent to the resource poster notifying them of the claimer and their contact information.

### Acceptance Criteria

1. **Given** that I'm a user
   - **When** I navigate to the resource details page
   - **Then** I will see information about the resource and a form to fill out specifying my contact information and how much of the resource I wish to claim.
2. **When** I fill out the form and hit submit with valid information
   - **Then** I will receive a message that the resource has been claimed and the quantity should update on the page.
