MAIN ALGORITHM
1.	Start the system and display the student or librarian access options.
2.	Register a student using name, class, student ID, date of birth and required contact details; store teacher details if required by school policy.
3.	Allow the registered student to log in and search for a book by title, author or category.
4.	Display matching book details, including title, author, category, page count, age restriction and availability.
5.	If no matching book is found, display a message and allow another search.
6.	If the selected book is unavailable, display an unavailable message and do not create a borrowing transaction.
7.	Retrieve the student's date of birth and calculate age; compare it with the book's age restriction.
8.	If the student does not meet the restriction, reject the request and display the reason.
9.	Count the student's active borrowed books. If the count is already two, reject another borrowing request.
10.	Use the approved page-count duration policy to calculate the borrowing period and due date.
11.	Display the due date, duration, terms and conditions, and Agree and Decline options.
12.	If the student declines, cancel the request and end that transaction.
13.	If the student agrees, save the borrowing record, set the book status to Borrowed and send a confirmation to the registered contact channel.
14.	Schedule a reminder one day before the due date.
15.	For an extension request, retrieve the selected loan and collect current chapter, pages read and reason.
16.	Retrieve total pages from the catalogue and calculate remaining pages; do not ask the student to supply the total page count.
17.	Check whether the book has already been extended and whether it is overdue. Apply the final school-approved eligibility rules.
18.	If eligible for review, set the request status to Under Review for 2–3 hours, then automatically evaluate it and record approval or rejection.
19.	If approved, calculate and save the new due date according to the approved maximum extension period; notify the student.
20.	When a student returns a book, require the librarian to locate the borrowing record, physically receive and inspect the book, and confirm the return.
21.	Set the book status to Available if it is in acceptable condition or Damaged if damage is recorded; update the return date and notify the student.
22.	Regularly check active loans. Send a reminder one day before due date and mark unreturned loans overdue after the due date.
23.	Allow an authorised librarian to view records and add, update, withdraw or flag book records, and monitor available, borrowed, overdue, damaged and missing books.
