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

