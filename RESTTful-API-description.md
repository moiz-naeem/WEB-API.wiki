# RESTful API description

## Overview



The Librarian API serves the needs of people interested in keeping track of their collection of books. The system allows people to establish their own libraries, either just for their private use or to share information about their collections with others.
It facilitates the storage and retrieval of detailed information for each book in the libraries in the system. You can use this API from your home to get all the information you need about books, including metadata such as title, author, and availability status. You can keep track of which books you have and which you have since let go.

In a broader imaginary system, this API could exist as part of a distributed library system, where users can showcase, wish-list, borrow and even sell or trade their books on connected marketplaces. The data could also be used for discussion forums for book enthusiasts, or used books sellers could hunt for rare books for their customers through the API.



---

## Main concepts and relations

API deals with four concepts, which are users, libraries, books and works.
User is a person register to the system, which then can create libraries which are collections of books.
User can have multiple libraries.
Book is an instance of work with some additional detail, where work is the essential information about that book.
 
![System overview](https://github.com/moiz-naeem/WEB-API/assets/32382123/52da19ae-2ebc-4d6a-8a48-4e9257442f16)

---

## API uses


The API provides a way for people to store information about their book collection, and to search for book information.

It keeps track of information about different "libraries" or user's book collections. Users can keep track of their owned books, and the status of their books using the API (adding or removing a book, or updating book status).

The API book information search looks up book information from the database of books. If no book information is found then it needs to be added to the database; information could be looked up from other existing APIs and saved to our database for quick retrieval.

To explore the books, users need to create an account, including a username, ID, and email. All user information is securely stored in the database. Users can then send queries to find a book or, if the book is available, reserve it. When a user reserves a book, the book's status changes to "borrowed," and it's linked to the user's account who borrowed it. This way, the API helps users easily discover and borrow books they are interested in.

An online learning platform like Moodle could leverage the Librarian API to enhance its course material accessibility for both educators and students. For example Moodle could include information about course books; if Librarian users have marked a course book as borrowable, they can show that someone is willing to borrow it from their collection.
Additionally, existing libraries could also list their books in Librarian to advertise their collections.


One service that the Librarian API could provide through wish-lists and book statuses is real-time alerts when a particular book is constantly in borrowed status in an area, indicating that the demand for the book is higher than the number of available copies. Booksellers or libraries could use this data to estimate which books they want to get in stock, or even build an automated online ordering system based on the API data to ensure that there are always enough of the right type of book available.


---
## Related work

[Discogs API](https://www.discogs.com/developers/) is quite similar to our systems, but in Discogs cause they are listing musical records instead of books.
Their documentation says it is RESTful.
Collection of records is called folder and abstract of the item is called release, instance of release is simply called collection item.
Adding new item to folder is done sending post request into ``/users/{username}/collection/folders/{folder_id}/releases/{release_id}``,
which will add instance of release with id of ``release_id`` into folder with id with ``folder_id`` for user with name ``username``.

Finna API provides a way to perform searches to the materials that organization participating in the Finna system are hosting. These organization consist of public libraries, archives and museums. Material types are varied, they can be books, articles, images, physical objects, videos, maps, audiobooks, etc. API is read only. In detail, the [Finna API](https://api.finna.fi/swagger-ui/?url=%2Fapi%2Fv1%3Fswagger) provides various endpoints, such as /record for fetching records from the primary index, /search for searching the primary index, and /bazaar/browse for obtaining Bazaar browse URLs. The API employs HTTP methods like GET and POST for specific functionalities, emphasizing the principles of Representational State Transfer (REST). Classifying the Finna API, it aligns with the RESTful style, particularly falling into the CRUD REST category. Some clients use the API to find [images related to some keyword](https://finto.fi/koko/en/page/p31083), some just randomly serve images in a interesting context such [memory game](http://natlibfi.github.io/NDL-VuFind2/api/memory-game.html) or [slide show](http://natlibfi.github.io/NDL-VuFind2/api/demo.html).




---


## Resources allocation

| Task                   | Students         | Estimated Time |
|------------------------|------------------|-----------------|
| Meeting                | All              | 2h              |
| Repo and Wiki Setup    | Moiz             | 0.5h            |
| Writing main concepts  | Santeri          | 0.5h            |
| Overview and API uses  | Mikki & Moiz     | 2h each         |
| Related APIs search    | Santeri & Mikki  | 1h each         |
