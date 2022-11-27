# Purpose

* To make sure that the code is working correctly.
* To decrease duplicate code as much as possible.
* To detect warnings and errors that still occurring in behind the code.
* To make the code more easily understandable for team members and others.

# Steps

## Review

1. Team members do code walkthrough to understand behavior of the codes.
2. Check all `.py` files with the _**flake8**_ and _**pylint**_.
3. If team members encounter problems, post the problems on project **Issues**

## Rework

4. All team members discuss about problem they have encounter during in **Review** 
and find possible solution together.
5. If the writer of code that have problems doesn't agree with the solution, they must explain the reasons why to other members.
6. Close the issue with useful comment when all members agree with solution.
7. Create _**unittests**_ for created features and test them.
8. Review the code by repeat **Review** again.

## Follow-Up

9. Create pull request when update feature branch and tested it, then wait for team members to follow-up to review and approve that update.

# Code Review Checklist

Compare the code between **beta branch** and **feature branch**, then review the different of the changed code. 

## Format

[ ] Docstring for classes and methods are wrote in correct format

[ ] Docstring for classes and methods are wrote clearly and understandable.

[ ] All classes and methods naming convention wrote clearly, understandable and in correct format.

[ ] All variables naming convention clear and understandable in correct format.

## Refactor

[ ] No duplicate code with long statement and logic error.

[ ] Methods should do one work.

[ ] No lazy class.

[ ] No unnecessary `if` `else` statements.

[ ] No unnecessary method (method that only use one time).

## Website

> Use `python manage.py runserver` to test this checklist

[ ] Feature styles and fonts display in correct on website.

[ ] URLs mapping work correctly.

[ ] Buttons and hyperlinks in website work correctly.

[ ] Website match expectation in term of style and look.