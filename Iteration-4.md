# Goal

Web application is deployable on host server and users can travel on website without encounter the error messages.

# Task

All tasks are recorded on Project Board for [Iteration 3](https://github.com/users/KwangSensei/projects/4/views/6)

# Acceptance Criteria

1. Users register their username and password, then be able to use them for login to website.
2. Users able to **edit** or **delete** only their own created fiction. Other users cannot **edit** or **delete** other user's fiction.
3. Display all submitted fictions of the user in user profile page.
4. Web application display friendly looking, and user can easily find the links on the website.
5. User must login before comment, redirect to login page if not logged in.

# Retrospective

## What went right

* Successfully updated and improved templated to be friendly looking and clean.
* Successfully query all summited fictions to display on user profile page.
* All URLs mapping and redirect page successfully.
* Users can comment on chapter page. All comments display on comment history.
* We can now load static files.

## What went wrong

* Users still edit or delete on every fiction, even they are not submitted by that user.
* Insert image feature is not working because conflict on media URLs.