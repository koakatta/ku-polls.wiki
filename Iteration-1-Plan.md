# Goal
A working web application that displays poll questions, allows a visitor to select a poll question and choose from a list of responses. The application correctly displays the number of "votes" for each choice in the selected poll question. Results persist across restarts of the application.
# Features
1. Display a page showing a list of current poll questions.
2. Each poll question has a publication date (starting date) and the question is not shown before the starting date.
3. Each poll question has a link to a page displaying the question and a list of choices. A visitor can select a choice and press a button to submit a vote. His vote is recorded.
4. After voting, a visitor can see the total votes for each choice on a poll question.
5. Poll questions and choices are saved to a database.
6. Poll questions are created using the admin interface (no custom interface yet).
# Tasks
1. Create a poll application with Question and Choice model classes (Tutorial part 2).
2. Design the UI and navigation.
* home page (index) displays a list of poll questions with links to each question
* question detail page displays poll questions and a list of choices with a way of selecting a choice
* results page displays vote totals for a particular question, with navigation links
3. Implement the view for the home page and start of question detail page (Tutorial part 3)
4. Implement a web form for question detail page, and back-end to handle the form submission and record a vote (Tutorial part 4)
5. Write Unit Tests (Tutorial part 5)
* test that the question is not displayed before starting date (pub_date)
* test that question is displayed after the pub_date
* test that the index page displays correctly even if no poll questions available
* test that "votes" are counted correctly - this is not in the tutorial
6. Add CSS styling (Tutorial part 6)
7. Add at least 2 interesting questions to the application
# Evaluation Criteria
1. Application runs and displays a list of current poll questions.
2. User can select a poll question, see a list of choices, select a choice, and submit his choice. His selection is added to the "vote" count for the selected choice.
3. After the user submits his choice, the application shows vote totals for each answer to a question.
4. Application passes all unit tests.
5. All navigation links work correctly.
6. Application has some CSS styling and the text is easy to read.
7. Application has at least 2 interesting questions. No dumb questions like "What's up?", "How do you feel?".
8. All code committed to GitHub on iteration1 branch and merged into master.
# Retrospective Summary
1. I implement all the goals and tested the application so no error and ready to implement new features.
2. Learned how to make a web application using Django
3. I don't know how to use html language very well.
4. I still not know very much about Django so improving application will be hard.