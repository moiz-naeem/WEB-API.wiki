# Database design and implementation

## Database design


![database schema picture](https://raw.githubusercontent.com/moiz-naeem/WEB-API/main/misc/Librerian%20-%20DB%20diagram.png)


The User table holds key information about the system's users. The users can have zero to multiple libraries. If they borrow books from other users' libraries, this will be reflected in the Book table's borrower_id.

The Book table keeps track of each book's current status. It is connected to Work table, which holds information about different books, so there is no need to save info such as book cover to multiple places. The validity start and end dates can be used to keep track of how long the book is meant to be in it's current status, but we are not storing history information of the status.

The Work table stores book information which doesn't change and can be shared between many copies of the same work (=in real world there are multiple printed copies of a book).

The Library table tells us where books are located and how the library can be contacted. All libraries must have one main owner (a user), but the library's contact information can point anywhere, allowing the use of shared email addresses and work phones.




### User
|   **Name**    | **Type** |  **Restrictions**  |    **Description**    | **Characteristics** | **Links** |
| :-----------: | :------: | :----------------: | :-------------------: | :-----------------: | :-------: |
|      id       | integer  |                    |                       |     primary key     |           |
|    handle     | varchar  | letters or numbers |      user handle      |  not null, unique   |           |
|  first_name   | varchar  |      letters       |  first name of user   |      not null       |           |
|   last_name   | varchar  |      letters       | last name of the user |      not null       |           |
|     email     | varchar  |      RFC 5321      |   email of the user   |  not null, unique   |           |
| contact_phone | varchar  | valid phone number |     phone of user     |                     |           |

### Library
|    **Name**    | **Type** |  **Restrictions**  |         **Description**         | **Characteristics** | **Links**  |
| :------------: | :------: | :----------------: | :-----------------------------: | :-----------------: | :--------: |
|       id       | integer  |                    |                                 |     primary key     |            |
|      name      | varchar  | letters or numbers |       name of the library       |  not null, unique   |            |
| address_line_1 | varchar  | letters or numbers |       address of library        |                     |            |
| address_line_2 | varchar  | letters or numbers | additional address information  |                     |            |
|      city      | varchar  |      letters       |         city of library         |                     |            |
|    country     | varchar  | ISO 3166-1 alpha-2 |       country of library        |                     |            |
|  postal_code   | varchar  | valid postal code  |     postal code of library      |                     |            |
| contact_email  | varchar  |      RFC 5321      |        email of library         |  not null, unique   |            |
|    owner_id    | integer  |      valid id      | id of user who owns the library |      not null       | fk User.id |

### Book
|    **Name**    | **Type** |  **Restrictions**  |                               **Description**                                | **Characteristics** |   **Links**   |
| :------------: | :------: | :----------------: | :--------------------------------------------------------------------------: | :-----------------: | :-----------: |
|       id       | integer  |                    |                                                                              |     primary key     |               |
|     status     | integer  |        enum        | only allows specific values (available, borrowed, private, removed, on hold) |      not null       |               |
|     notes      | varchar  | letters or numbers |                         user defined notes for book                          |                     |               |
|   condition    | varchar  | letters or numbers |                        rating of the books condition                         |                     |               |
| validity_start | datetime |      ISO 8601      |                       datetime when book was borrowed                        |                     |               |
|  validity_end  | datetime |      ISO 8601      |                          datetime when book is due                           |                     |               |
|    work_id     | integer  |      valid id      |                           id of work that book is                            |      not null       |  fk Work.id   |
|   library_id   | integer  |      valid id      |                         id of library where book is                          |      not null       | fk Library.id |
|  borrower_id   | integer  |      valid id      |                    id of user who has borrowing the book                     |                     |  fk User.id   |

### Work
| **Name** | **Type** |  **Restrictions**  |          **Description**           | **Characteristics** | **Links** |
| :------: | :------: | :----------------: | :--------------------------------: | :-----------------: | :-------: |
|    id    | integer  |                    |                                    |     primary key     |           |
|  title   | varchar  | letters or numbers |           title of work            |      not null       |           |
|  author  | varchar  |     valid name     |         author of the work         |      not null       |           |
|  cover   | varchar  |      RFC3986       |         URL to cover image         |                     |           |
|   isbn   | varchar  |     valid isbn     | international standard book number |                     |           |



---

## Database implementation


Database used is SQLite.

### Requirements
* SQLAlchemy
* Flask
* Flask-SQLAlchemy
* pytest (for running tests)

To install depencies run to following line.
```
pip install -r requirements.txt
```
---

To test database run the following:

```
pytest db_test.py
```




## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 