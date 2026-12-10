A4 GradeBook Program

What it does? - This program will look up a student by name in a grade book which is stored as a Python dict. If the student is found it will output their scores, their average, their highest score, how many of their scores are above average and their scores in descending order. If the student is not found it will ask if you'd like to add them, take their scores and then display the same information.

How to run it? - Need to have a python runner, try typing in a name and inputing scores like 85,92,83

<img width="450" height="300" alt="Screenshot 2026-12-09 at 7 13 28 PM" src="https://github.com/user-attachments/assets/f30bcd18-76ea-412e-a0be-19b41c96ef93" />

Why does it matter whether a function changes the original data or works on a copy?
- It's important because if a function alters the original data then every other part of the program that uses that data will see that change as well and you can end up with all sorts of bugs that are very difficult to track down. In my grade book I used sorted(scores, reverse=True) which creates a sorted copy so the original scores for each student remain in the order they were entered. If I'd used scores.sort() instead then the actual data in the grade book would have been permanently re-ordered. In a real CRM or database scenario you'd be very much in danger of corrupting customer data that other people and other reports would be relying on if you accidentally changed the original record. You have to be absolutely clear in your head as to whether a function is going to edit in place or return a copy.
