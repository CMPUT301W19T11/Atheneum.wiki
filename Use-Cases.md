### Purpose: 
Document the user stories provided using the use case table format described in class. The tables are intended to highlight the behavior and interactions between users and the "system" (app) without constraining the implementation. 

### Tables: 
| Use Case Name | AddNewOwnerBook |
| --- | --- |
| Covered User Stories | US 01.01.01 |
| Participating Actors | Owner |
| Goal | Add new owner book with title, author, ISBN, and description |
| Trigger | Owner chooses option to add new book |
| Precondition | Owner knows book title, author, ISBN, and description |
| Postcondition | New book is in owner's list of owned books<br> New book is available |
| Basic Flow | 1. System prompt for book title, author, ISBN, and description <br> 2. Owner adds book title, author, ISBN, and description <br> 3. Owner confirms details |

| Use Case Name | GetBookDescription |
| --- | --- |
| Covers User Stories | US 01.02.01 |
| Participating Actors | Owner |
| Goal | Get book description by scanning it off the book |
| Trigger | Owner scans book |
| Precondition | Book has an ISBN |
| Postcondition | Owner knows book description |
| Basic Flow | 1. System gets book ISBN<br> 2. System displays book description<br>  |
| Exceptions |  |
| Notes |  |


| Use Case Name | GiveBookStatus |
| --- | --- |
| Covers User Stories | US 01.03.01 |
| Participating Actors | Owner, Borrower |
| Goal | Give each book a status of one of the following: available, requested, accepted, or borrowed |
| Trigger | Actor chooses to view the book |
| Precondition | Book has title, author, and description |
| Postcondition | Book has one of four statuses |
| Basic Flow | 1. System gets book from database<br> 2. System returns book and displays book status<br>  |
| Exceptions |  |
| Notes |  |

| Use Case Name | GiveBookStatus |
| --- | --- |
| Covers User Stories | US 01.03.01 |
| Participating Actors | Owner, Borrower |
| Goal | Give each book a status of one of the following: available, requested, accepted, or borrowed |
| Trigger | Actor chooses to view the book |
| Precondition | Book has title, author, and description |
| Postcondition | Book has one of four statuses |
| Basic Flow | 1. System gets book from database<br> 2. System returns book and displays book status<br>  |
| Exceptions |  |
| Notes |  |

| Use Case Name | ViewAllOwnerBooks |
| --- | --- |
| Covers User Stories | US 01.04.01 |
| Participating Actors | Owner |
| Goal | View all owner books along with descriptions, statuses, and current borrowers |
| Trigger | Owner chooses to view his books |
| Precondition | Owner has books<br> Owner books have descriptions, statuses, and borrowers currently |
| Postcondition | Owner's books display descriptions, status, and borrowers |
| Basic Flow | 1. System retrieves book information for owner<br> 2. System display owner's books in list |
| Exceptions |  |
| Notes |  |

| Use Case Name | ViewAllOwnerBooksByStatus |
| --- | --- |
| Covers User Stories | US 01.05.01 |
| Participating Actors | Owner |
| Goal | View all owner books filtered based on book status |
| Trigger | Owner chooses to view books |
| Precondition | Filter for status has been set<br> Owner has books with status<br> Owner books have descriptions, statuses, and borrowers currently |
| Postcondition | Displayed books belong to owner and have same status as filter |
| Basic Flow | 1. System retrieves book information for owner<br> 2. System filters books by status<br> 3. System display owner's books in list |
| Exceptions |  |
| Notes |  |

| Use Case Name | ViewAndEditBookDescription |
| --- | --- |
| Covers User Stories | US 01.06.01 |
| Participating Actors | Owner |
| Goal | Allow owner to view and edit owned book descriptions |
| Trigger | Owner views own book description |
| Precondition | Owner has book<br> Owner is viewing list of owned books |
| Postcondition | Book has new description<br> Other fields (title, author) of book remain the same |
| Basic Flow | 1. System displays book description<br> 2. Owner chooses to edit book description<br> 3. Owner changes description<br> 4. Owner confirms change<br> 5. System updates book description |
| Exceptions |  |
| Notes |  |

| Use Case Name | OwnerDeleteBook |
| --- | --- |
| Covers User Stories | US 01.07.01 |
| Participating Actors | Owner |
| Goal | Owner delete a book from owned book list |
| Trigger | Owner chooses to delete book |
| Precondition | Owner is browsing owned books<br> Book exists |
| Postcondition | Book is not listed in owner's books |
| Basic Flow | 1. System removes book from owner's book list<br> 2. System stops displaying the book in owner's book list |
| Exceptions |  |
| Notes |  |

| Use Case Name | ProfileWithUniqueUsernameAndContactInfo |
| --- | --- |
| Covers User Stories | US 02.01.01 |
| Participating Actors | Owner, Borrower |
| Goal | Show profile with unique username and contact info for owners and borrowers |
| Trigger | User selects personal user profile |
| Precondition | User exists in database<br> User has username and contact information |
| Postcondition | System displays username and contact information for user |
| Basic Flow | 1. System retrieves user information<br> 2. System displays user profile page |
| Exceptions |  |
| Notes |  |

| Use Case Name | EditContactInfo |
| --- | --- |
| Covers User Stories | US 02.02.01 |
| Participating Actors | Owner, Borrower |
| Goal | User edits contact information for profile |
| Trigger | User selects personal profile page |
| Precondition | User exists in database |
| Postcondition | System displays updated user info |
| Basic Flow | 1. User chooses edit option<br> 2. User makes changes to profile<br> 3. User confirms changes<br> 4. System updates changes |
| Exceptions |  |
| Notes |  |

| Use Case Name | RetrieveAndShowAUser |
| --- | --- |
| Covers User Stories | US 02.03.01 |
| Participating Actors | Owner, Borrower |
| Goal | Retrieve and show a presented username |
| Trigger | User enters a username to look for |
| Precondition | User knows username to search for |
| Postcondition | Profile of presented username is shown |
| Basic Flow | 1. User chooses to search for username<br> 2. System retrieves user based on search term<br> 3. System displays search result as user profile |
| Exceptions | 2.1 User does not exist<br> 2.2 System returns dialog indicating username does not exist |
| Notes |  |

| Use Case Name | SearchForBook |
| --- | --- |
| Covers User Stories | US 03.01.01 |
| Participating Actors | Borrower |
| Goal | Use keywords to search for available or requested books based on description |
| Trigger | User enters keywords |
| Precondition | Book descriptions contain keywords |
| Postcondition | System displays matching books as list |
| Basic Flow | 1. User searches for keywords<br> 2. System searches descriptions for keywords<br> 3. System returns matches |
| Exceptions |  |
| Notes |  |

| Use Case Name | ShowAvailableAndRequestedBooks |
| --- | --- |
| Covers User Stories | US 03.02.01 |
| Participating Actors | Borrower |
| Goal | Have search results show available and requested books |
| Trigger | User searches for books |
| Precondition | Books exist in database |
| Postcondition | System displays matching books with description, owner, and status as list |
| Basic Flow | 1. System looks for books based on user search<br> 2. System gets matches<br> 3. System returns book descriptions, owners, and statuses for matches |
| Exceptions |  |
| Notes |  |

| Use Case Name | BorrowerRequestBooks |
| --- | --- |
| Covers User Stories | US 04.01.01 |
| Participating Actors | Borrower |
| Goal | Request books that are not accepted or borrowed |
| Trigger | Borrower requests a book |
| Precondition | Book is not accepted or borrowed |
| Postcondition | Owner gets request notification |
| Basic Flow | 1. Request is processed and sent to owner |
| Exceptions |  |
| Notes |  |

| Use Case Name | BorrowerViewRequestedBooks |
| --- | --- |
| Covers User Stories | US 04.02.01 |
| Participating Actors | Borrower |
| Goal | Borrower view requested books with description and owner |
| Trigger | Borrower chooses to see requested books |
| Precondition | Borrower has requested books |
| Postcondition | Requested books displayed in list with details |
| Basic Flow | 1. System gets borrower's book info<br> 2. System returns requested books with descriptions and owner names |
| Exceptions |  |
| Notes |  |

| Use Case Name | NotifyOwnerOfRequest |
| --- | --- |
| Covers User Stories | US 04.03.01 |
| Participating Actors | Owner |
| Goal | Notify owner of book request by borrower |
| Trigger | Borrower makes book request |
| Precondition | Borrower wants book<br> Owner owns book |
| Postcondition | Owner needs to make decision for request |
| Basic Flow | 1. Request processed by system<br> 2. Owner sent notification |
| Exceptions |  |
| Notes |  |

| Use Case Name | OwnerViewRequestsOnBook |
| --- | --- |
| Covers User Stories | US 04.04.01 |
| Participating Actors | Owner |
| Goal | Owner views all requests on one book |
| Trigger | Owner selects book |
| Precondition | Owner owns book |
| Postcondition | Owner gets list of requesting borrowers |
| Basic Flow | 1. System gets book info<br> 2. System returns book info as list of borrowers who made requests |
| Exceptions |  |
| Notes |  |

| Use Case Name | OwnerAcceptRequest |
| --- | --- |
| Covers User Stories | US 05.01.01 |
| Participating Actors | Owner |
| Goal | Owner decides to accept a book request from borrower |
| Trigger | Owner accept request |
| Precondition | Owner owns book<br> Borrower wants book and made request |
| Postcondition | Borrower gets book |
| Basic Flow | 1. System processes request acceptance<br> 2. Book status changes to accepted<br> 3. Borrower notified of change |
| Exceptions |  |
| Notes |  |

| Use Case Name | OwnerDeclineRequest |
| --- | --- |
| Covers User Stories | US 05.02.01 |
| Participating Actors | Owner |
| Goal | Owner decides to decline a book request from borrower |
| Trigger | Owner declines book request |
| Precondition | Owner owns book<br> Borrower wants book and made request |
| Postcondition | Book becomes available |
| Basic Flow | 1. System processes request decline<br> 2. Book status changes to available |
| Exceptions |  |
| Notes |  |

| Use Case Name | NotifyBorrowerOfAcceptedRequest |
| --- | --- |
| Covers User Stories | US 05.03.01 |
| Participating Actors | Borrower |
| Goal | To notify borrower of accepted book request |
| Trigger | Book request accepted |
| Precondition | Borrower made book request |
| Postcondition | Borrower gets book and status is accepted |
| Basic Flow | 1. System processes request acceptance by owner<br> 2. Book status changes to accepted<br> 3. Borrower notified of acceptance |
| Exceptions |  |
| Notes |  |

| Use Case Name | ShowBorrowerAcceptedBooks |
| --- | --- |
| Covers User Stories | US 05.04.01 |
| Participating Actors | Borrower |
| Goal | Show borrower list of accepted books with description and owner |
| Trigger | Borrower views accepted books |
| Precondition | Borrower has accepted books |
| Postcondition | System displays list of accepted books with description and owner |
| Basic Flow | 1. System gets book info<br> 2. System returns books of borrower that are accepted |
| Exceptions |  |
| Notes |  |

| Use Case Name | LendBookByScanningIsbn |
| --- | --- |
| Covers User Stories | US 06.01.01 |
| Participating Actors | Owner |
| Goal | Owner lend book by scanning ISBN |
| Trigger | Owner scans ISBN |
| Precondition | Book belongs to owner<br> Owner accepted book request |
| Postcondition | Book becomes borrowed by borrower |
| Basic Flow | 1. System processes book ISBN<br> 2. System gets book info based on ISBN<br> 3. System changes book status |
| Exceptions |  |
| Notes |  |

| Use Case Name | BorrowerConfirmAcceptedBookByIsbn |
| --- | --- |
| Covers User Stories | US 06.02.01 |
| Participating Actors | Borrower |
| Goal | Borrower confirm accepted book by scanning ISBN code to confirm acceptance and borrowed status |
| Trigger | Borrower scans book ISBN |
| Precondition | Book belongs to owner<br> Owner accepted book request<br> Owner scanned ISBN |
| Postcondition | Book becomes borrowed by borrower |
| Basic Flow | 1. System processes book ISBN<br> 2. System gets book info based on ISBN<br> 3. System changes book status |
| Exceptions |  |
| Notes |  |

| Use Case Name | BorrowerViewBorrowedBooks |
| --- | --- |
| Covers User Stories | US 06.03.01 |
| Participating Actors | Borrower |
| Goal | Borrower view list of borrowed books with details |
| Trigger | Borrower views borrowed books |
| Precondition | Borrower has borrowed books |
| Postcondition | System displays list of borrowed books with description and owner username |
| Basic Flow | 1. System retrieves borrowed books of user<br> 2. System gets book info including description and owner username<br> 3. System returns filtered list of book info |
| Exceptions |  |
| Notes |  |

| Use Case Name | ReturnBookByIsbn |
| --- | --- |
| Covers User Stories | US 07.01.01 |
| Participating Actors | Borrower |
| Goal | Borrower returns book by scanning ISBN |
| Trigger | Borrower scans ISBN |
| Precondition | Book is borrowed by borrower |
| Postcondition | Books becomes available |
| Basic Flow | 1. System processes ISBN<br> 2. System gets book info including status<br> 3. System changes book status and borrower borrowed books |
| Exceptions |  |
| Notes |  |

| Use Case Name | OwnerGetsBookBackByIsbn |
| --- | --- |
| Covers User Stories | US 07.02.01 |
| Participating Actors | Owner |
| Goal | Owner gets borrowed book back by scanning ISBN to confirm return of book |
| Trigger | Owner scans ISBN |
| Precondition | Book ISBN was scanned by borrower |
| Postcondition | Book becomes available |
| Basic Flow | 1. System processes ISBN<br> 2. System gets book info including status<br> 3. System changes book status and borrower borrowed books |
| Exceptions |  |
| Notes |  |

| Use Case Name | AttachPhotoToBook |
| --- | --- |
| Covers User Stories | US 08.01.01 |
| Participating Actors | Owner |
| Goal | Owner attach photo to an owned book |
| Trigger | Owner chooses to attach photo |
| Precondition | Owner owns book<br> Owner has photo |
| Postcondition | Book has photo |
| Basic Flow | 1. Owner chooses photo<br> 2. Owner confirms photo<br> 3. System updates book photo |
| Exceptions |  |
| Notes |  |

| Use Case Name | DeleteBookPhoto |
| --- | --- |
| Covers User Stories | US 08.02.01 |
| Participating Actors | Owner |
| Goal | Owner deletes photo for book |
| Trigger | Owner selects photo |
| Precondition | Book has photo<br> Owner owns book |
| Postcondition | Book no longer has photo |
| Basic Flow | 1. Owner chooses to delete photo<br> 2. System removes photo |
| Exceptions |  |
| Notes |  |

| Use Case Name | ViewBookPhoto |
| --- | --- |
| Covers User Stories | US 08.03.01 |
| Participating Actors | Borrower, Owner |
| Goal | User view attached photo for book |
| Trigger | User selects book photo |
| Precondition | Book has photo |
| Postcondition | System displays book photo |
| Basic Flow | 1. System retrieves book photo<br> 2. System displays photo |
| Exceptions |  |
| Notes |  |

| Use Case Name | GeoLocationToLendBook |
| --- | --- |
| Covers User Stories | US 09.01.01 |
| Participating Actors | Owner |
| Goal | Specify location on map where owner lends book |
| Trigger | Owner accepts book request |
| Precondition | Owner owns book<br> Book has request |
| Postcondition | Book exchange has location |
| Basic Flow | 1. System prompt location for exchange<br> 2. Owner chooses geo location<br> 3. System updates book info and displays location |
| Exceptions |  |
| Notes |  |

| Use Case Name | GeoLocationToBorrowBook |
| --- | --- |
| Covers User Stories | US 09.02.01 |
| Participating Actors | Borrower |
| Goal | View location on map where borrower goes to get book |
| Trigger | Borrower views book exchange location |
| Precondition | Owner chose book exchange location |
| Postcondition | System displays geo location on map |
| Basic Flow | 1. System retrieves book info and location<br> 2. System displays geo location for exchange on map |
| Exceptions |  |
| Notes |  |

| Use Case Name | SeeUserRating |
| --- | --- |
| Covers User Stories | US 10.01.01 |
| Participating Actors | Borrower or Owner |
| Goal | View the owner and borrower ratings for another user |
| Trigger | User searches for another user |
| Precondition | User knows what their search term is<br> User knows which other user they want to view |
| Postcondition | User sees the selected (other) user's owner and borrower ratings |
| Basic Flow | 1. User searches for another user<br> 2. System displays list of users based on the search term<br> 3. User selects another profile to view<br> 4. System displays selected user's profile<br> 5. System displays selected user's owner and borrower ratings in the profile |
| Exceptions |  |
| Notes |  |

| Use Case Name | RateBorrowerAfterReturn |
| --- | --- |
| Covers User Stories | US 10.02.01 |
| Participating Actors | Owner |
| Goal | Give the borrower a rating after they have returned the book |
| Trigger | Owner receives the borrowed book as a return |
| Precondition | Borrower has returned the book<br> Owner has received the book<br> Owner knows what rating they would like to give the borrower |
| Postcondition | Owner has given the borrower a rating based on the returned book's condition and the experience with the borrower |
| Basic Flow | 1. Owner receives returned book and scans it into the system<br> 2. System updates to reflect that the book has been returned<br> 3. System prompts owner to leave a rating for the borrower<br> 4. Owner selects their rating for the borrower<br> 5. System receives the rating<br> 6. System updates the borrower's rating to account for the newly added rating, if needed |
| Exceptions |  |
| Notes |  |

| Use Case Name | RateOwnerAfterReturn |
| --- | --- |
| Covers User Stories | US 10.03.01 |
| Participating Actors | Borrower |
| Goal | Give the owner a rating after the borrower has returned the book |
| Trigger | Borrower returns the borrowed book to the owner |
| Precondition | Borrower has returned the book<br> Owner has received the book<br> Borrower knows what rating they would like to give the owner |
| Postcondition | Borrower has given the owner a rating based on the borrowed book's condition and the experience with the owner |
| Basic Flow | 1. Borrower scans the book into the system to mark their return<br> 2. System updates to reflect that the book has been returned<br> 3. System prompts borrower to leave a rating for the owner<br> 4. Borrower selects their rating for the owner<br> 5. System receives the rating<br> 6. System updates the owner's rating to account for the newly added rating, if needed |
| Exceptions |  |
| Notes |  |

| Use Case Name | ViewGoodreadsBookRating |
| --- | --- |
| Covers User Stories | US 10.04.01<br> US 10.05.01 |
| Participating Actors | Borrower |
| Goal | View Goodreads ratings and reviews of a book |
| Trigger | Borrower opens the details page of a book |
| Precondition | Borrower knows what book they want to view ratings of<br> Selected book's ISBN is valid and exists on Goodreads<br> Ratings for the selected book exist on Goodreads |
| Postcondition | Borrower sees Goodreads ratings and reviews of the selected book |
| Basic Flow | 1. Borrower searches for a book<br> 2. System displays books matching search criteria<br> 3. Borrower selects a book to view details<br> 4. System accesses Goodreads API to retrieve rating and review data for the selected book<br> 5. System displays details for the book, including ratings and reviews from Goodreads |
| Exceptions |  |
| Notes |  |

| Use Case Name | AutofillBookDetailsByIsbnScan |
| --- | --- |
| Covers User Stories | US 10.06.01 |
| Participating Actors | Owner |
| Goal | Automatically populate information relating to the book when adding or editing a book |
| Trigger | Owner adds or edits information of a book they own |
| Precondition | Selected book's ISBN is valid<br> Information for the selected book exists |
| Postcondition | Title, Author, Description, and ISBN fields are populated |
| Basic Flow | 1. Owner adds a new book or edits a book they own<br> 2. System displays editable fields, and option to fill by scanning ISBN<br> 3. Owner selects option to fill by scanning ISBN<br> 4. System accesses camera API to scan the ISBN<br> 5. Owner prompts system to scan<br> 6. System scans camera image and detects ISBN<br> 7. System reads the scanned ISBN to fill the ISBN field <br> 8. System accesses online APIs to find title, author, description of the book and populate those fields |
| Exceptions | 6. If there is no detectable ISBN<br> 6.1 System displays an error<br> 8. System is offline and unable to access APIs<br> 8.1 System displays an error message <br> 8.2 System leaves the title, author and description fields blank<br> 8.3.1 System displays prompt for owner to fill in those fields manually OR <br> 8.3.2 System notifies user that data could not be retrieved<br> 8.3.2.1 System leaves a placeholder in the field to be updated automatically when reconnected |
| Notes |  |

| Use Case Name | ResetForgottenPassword |
| --- | --- |
| Covers User Stories | US 10.07.01 |
| Participating Actors | User |
| Goal | Reset a user's password to a new one |
| Trigger | User forgets their password and decides to reset it |
| Precondition | User's account already exists |
| Postcondition | User's password has changed to their newly set one |
| Basic Flow | 1. User decides to reset password at login<br> 2. System sends an email to the provided login email<br> 3. User receives email<br> 4. User clicks reset link in email<br> 5. User fills out new password details<br> 7. System updates password to new password |
| Exceptions |  |
| Notes |  |

| Use Case Name | ShowBookRecommendationsUponReturn |
| --- | --- |
| Covers User Stories | US 10.08.01 |
| Participating Actors | Borrower |
| Goal | Show books borrowed by other users who also borrowed the book(ISBN) just returned |
| Trigger | Borrower scans book to return |
| Precondition | Borrower has already borrowed the book and currently has it, other users have previously borrowed the same book |
| Postcondition | Borrower sees other books borrowed by users who also borrowed the recently returned book |
| Basic Flow | 1. Borrower scans book to indicate return<br> 2. System updates the book status<br> 3. System shows borrower a list of books  |
| Exceptions | 3. If no other users have borrowed the returned book, show nothing or a message informing them of such |
| Notes |  |

| Use Case Name | ShowBookRecommendationsInApp |
| --- | --- |
| Covers User Stories | US 10.08.01 |
| Participating Actors | Borrower |
| Goal | Show popular books borrowed by other users |
| Trigger | Borrower wants to see recommendations |
| Precondition | Other users have borrowed any books at all |
| Postcondition | Borrower sees list of popular books they have not already borrowed |
| Basic Flow | 1. Borrower decides to see popular books <br> 2. System finds list of popular books<br> 3. System shows borrower a list of popular books without the books they have already borrowed |
| Exceptions | 3. If no other users have borrowed any books, show nothing |
| Notes |  |