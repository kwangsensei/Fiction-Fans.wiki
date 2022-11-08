# Before review

1. Check .py file with pep8 and fix it.
1. Create unittest for feature that want to add and test it.
1. Check doc string in each class and method if some don't have, add it!
1. After push and update feature branch, use pull request and wait for other to review it.
1. Create checklist for reviewing.

# Reviewing

1. Every member reviewing code with checklist
1. All members comment on pull request and create issue for feature branch.

# Rework

1. Everyone discuss about issue that created and find possible solution together.
1. if the author thinks some issue shouldn't be fixed explain the reason to other members.
   * If all members agree with reason close that issue.
1. The author fixing code according to meeting then do before review step again.
1. Recheck code by reviewing step again.
1. Redo again until no issue is added.

# Code Review Checklist

### Format and comment

Compare code with beta branch and review what different in feature branch.
* Are comment for class and methods write in correct format?
* Are comment for class and methods write clear and understandable?
* Are class and methods name writer clear and understandable?
* Is all variables name clear and understandable?

### Refactor

Compare code with beta branch and review what different in feature branch.
* No duplication with long statement logic.
* The method doing one work.
* No lazy class.
* No unnecessary if, else statement.
* No unnecessary method (method that only use one time).

### Run server command
> Use python .\manage.py runserver then test this checklist?
* Do added feature display style and fonts correct on web browser?
* Do URL mapping work correctly?
* Do button and hyperlink in web page work correctly?
* Do web page match expectation in term of style and look?