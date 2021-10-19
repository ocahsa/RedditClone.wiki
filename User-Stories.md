# Subreddits

## As an authenticated user:
  **I should be able to `CREATE` a subreddit via a form:**
  - If the name I choose already exists as a subreddit, I should be thrown an error prompting me to choose a different name
  - On successful creation of the subreddit I should be redirected to the subreddit's page where I can now create posts or edit the subreddit

## As an unauthenticated and unauthorized user:
  **I should be able to navigate to specific subreddits and `READ` posts and read comments**
  - Clicking on a subreddits name should redirect me to the subreddit's page, where I can read the description and view posts created in the community
  - Clicking on a post in the subreddit should redirect me to an individual post page where I can now edit and delete my subreddit

## As an authenticated _AND_ authorized user:
  **I should be able to `UPDATE` a subreddit that belongs to me via a form:**
  - I should not be able to change the subreddit's slash identifier
  - I should be able to change everything else about the subreddit
  - On submit I should be prompted for my user password before updating subreddit information

## As an authenticated _AND_ authorized user:
  **I should be able to `DELETE` a subreddit that belongs to me via a button:**
  - I should be prompted to enter the slash name of the subreddit
  - On submit, the subreddit should be deleted and all posts in the subreddit should also be deleted

# Posts

## As an authenticated user:
  **I should be able to `CREATE` a post via a form:**
  - The form should validate to stop me from creating posts that do not have a title and a body
  - I should be able to optionally attach an image to my post
  - On successful creation of the post I should be redirected to the post's page where I can now edit or delete my post

## As an unauthenticated and unauthorized user:
  **I should be able to navigate to `READ` specific posts and their comments**
  - Clicking on a post's title should redirect me to the post's page, where I can read the description and view comments under the post
  - I should be able to look at how many upvotes a post has, but I should not be able to cast my own votes until I log in

## As an authenticated _AND_ authorized user:
  **I should be able to `UPDATE` a post that belongs to me via a form:**
  - I should be able to change the post's title, description and optional image

## As an authenticated _AND_ authorized user:
  **I should be able to `DELETE` a post that belongs to me via a button:**
  - I should be prompted to confirm that I want to delete my post as it is not a reversible action
  - On submit, the post should be deleted and all comments on the post should also be deleted
