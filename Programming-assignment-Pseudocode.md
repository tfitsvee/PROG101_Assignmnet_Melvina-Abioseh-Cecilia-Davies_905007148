. PSEUDOCODE
The following pseudocode describes the main logical processes. It is not executable source code.
4.1 Student Book Borrowing
START
  INPUT studentID
  VERIFY studentID
  IF studentID is valid THEN
      INPUT searchChoice
      SEARCH catalogue BY title, author OR category
      DISPLAY matching book details
      INPUT selectedBookID
      IF book is available THEN
          age = CALCULATE_AGE(student.dateOfBirth)
          IF age >= selectedBook.minimumAge THEN
              activeLoans = COUNT_ACTIVE_LOANS(studentID)
              IF activeLoans < MAX_BOOKS THEN
                  duration = CALCULATE_DURATION(book.pageCount)
                  dueDate = TODAY + duration
                  DISPLAY dueDate, terms AND conditions
                  INPUT agreement
                  IF agreement = TRUE THEN
                      SAVE borrowing record
                      SET book.status = "Borrowed"
                      SEND confirmation
                      SCHEDULE reminder for dueDate - 1 day
                  ELSE
                      DISPLAY "Request cancelled"
                  END IF
              ELSE
                  DISPLAY "Maximum of two active books reached"
              END IF
          ELSE
              DISPLAY "Age requirement not met"
          END IF
      ELSE
          DISPLAY "Book unavailable"
      END IF
  ELSE
      DISPLAY "Student verification failed"
  END IF
STOP
4.2 Book Extension Request
FUNCTION RequestExtension(studentID, bookID)
  INPUT currentChapter, pagesRead, reason
  totalPages = GET_CATALOGUE_PAGE_COUNT(bookID)
  remainingPages = totalPages - pagesRead
  IF bookID belongs to studentID AND loan is active THEN
      IF extensionAlreadyGranted = FALSE AND loan is not overdue THEN
          SET requestStatus = "Under Review"
          WAIT approved review period (2 to 3 hours)
          EVALUATE request using school-approved eligibility rules
          IF eligible = TRUE THEN
              newDueDate = CALCULATE_EXTENSION_DATE()
              UPDATE loan dueDate
              SET requestStatus = "Approved"
          ELSE
              SET requestStatus = "Rejected"
          END IF
          SEND decision notification
      ELSE
          DISPLAY "Request does not meet extension conditions"
      END IF
  ELSE
      DISPLAY "No eligible active borrowing record found"
  END IF
END FUNCTION
4.3 Book Returning
FUNCTION ConfirmBookReturn(bookID, studentID)
  librarian locates active borrowing record
  IF record exists THEN
      librarian physically receives and inspects book
      INPUT condition
      SET returnDate = TODAY
      IF condition = "Damaged" THEN
          SET book.status = "Damaged"
          RECORD damage details
      ELSE
          SET book.status = "Available"
      END IF
      UPDATE borrowing record as returned
      CHECK whether returnDate > dueDate
      SEND return confirmation
  ELSE
      DISPLAY "Borrowing record not found"
  END IF
END FUNCTION
4.4 Overdue Monitoring and Reminder
FUNCTION MonitorActiveLoans()
  FOR EACH loan IN activeBorrowingRecords
      IF loan.returned = FALSE THEN
          IF TODAY = loan.dueDate - 1 day THEN
              SEND due-date reminder
          END IF
          IF TODAY > loan.dueDate THEN
              SET loan.status = "Overdue"
              SEND overdue notification
          END IF
      END IF
  END FOR
END FUNCTION
4.5 Librarian Dashboard
FUNCTION LibrarianDashboard()
  INPUT username, password
  IF VERIFY_LIBRARIAN(username, password) = TRUE THEN
      REPEAT
          DISPLAY available, borrowed, overdue, damaged and missing books
          DISPLAY borrowing and extension records
          INPUT menuChoice
          CASE menuChoice OF
              "Add": ADD book record
              "Update": EDIT book record
              "Withdraw": WITHDRAW book record
              "View": DISPLAY selected records
              "Return": ConfirmBookReturn()
              "Exit": LOG OUT
          END CASE
      UNTIL menuChoice = "Exit"
  ELSE
      DISPLAY "Unauthorised access"
  END IF
END FUNCTION
