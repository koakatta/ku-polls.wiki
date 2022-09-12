# Goal
Polls web application with new features,better security,better navigation.
# Features
1. Redirect user to polls page if user enter blank link (localhost:portnum/).
2. User can set end date of a poll and poll will not accept more vote but can still view result.
3. Ended poll is still visible on polls list page but marked as ended.
4. go directly to result from main page
5. back to main page from poll page
6. remove vote again replace with back to polls index
7. result is displayed in table
8. End date can be null so poll is open forever
# maybe user login,user delete poll ,decorate ui
# Tasks
1. Implement redirect from main url to poll url.
2. Implement end date to database model.
3. Implement end date to admin menu.
4. Implement end date to poll.
5. Implement end date function.
6. test end date feature.
7. update test from iteration 1 and run test again.
8. put docstring on class.
9. put result into table
10. add is_published method to question class
11. add can_vote method to question class
12. change publish date testing in views to using method
13. add Back to List of Polls button
14. Externalize configuration data
# Evaluation Criteria
1. when user enter blank url web application will redirect to polls application.
2. End date is visible in each poll for user.
3. End date is changeable in admin menu.
4. End date field is in database model.
5. Polls cant be voted after end date.
6. User can still view result of poll after end date.
7. Configuration value is in .env file
# Retrospective Summary
1. redirecting from detail to index and displaying error message took a long time to figure out
2. other requirements is easy to implement
3. github issue didn't cover all iteration 2 requirements