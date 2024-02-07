# RESTful API description

## Overview



The Librarian API serves the needs of people interested in keeping track of their collection of books. The system allows people to establish their own libraries, either just for their private use or to share information about their collections with others.
It facilitates the storage and retrieval of detailed information for each book in the libraries in the system. You can use this API from your home to get all the information you need about books, including metadata such as title, author, and availability status. You can keep track of which books you have and which you have since let go.

In a broader imaginary system, this API could exist as part of a distributed library system, where users can showcase, borrow and even sell their books on connected marketplaces. The data could also be used for discussion forums for book enthusiasts, or used books sellers could hunt for rare books for their customers through the API.



---


## Main concepts and relations


The API provides a user-friendly way for people to search for book information.

It keeps track of information about different libraries and the books they have. Each library is described by its name, location, operating hours, and the books it contains. Every book comes with important details like its ID, title, author, location, and availability status. 

To explore the books, users need to create an account, including a username, ID, and email. All user information is securely stored in the database. Users can then send queries to find a book or, if the book is available, reserve it. When a user reserves a book, the book's status changes to "borrowed," and it's linked to the user's account who borrowed it. This way, the API helps users easily discover and borrow books they are interested in.

![](![](https://github.com/moiz-naeem/WEB-API/blob/main/API_model.jpg)

---

## API uses

An online learning platform like Moodle could leverage the Librarian API to enhance its course material accessibility for both educators and students. In this scenario, the service aims to provide a seamless experience for users seeking information about the relevant course material for their courses. By integrating the Librarian API, Moodle can directly link the course books with the course, enabling all enrolled students to access information regarding course books directly within the platform. Additionally, educators can recommend new books related to the course within the Moodle environment. For example, when educators design course content or recommend textbooks, they can directly link the new material/book with the course using the Librarian API.

One service that the Librarian API could provide is real-time alerts when a book is reserved for too long, indicating that the demand for the book is higher than the number of available copies. By integrating an automated online ordering system, the API could compare the data on the availability of all the books and automatically order additional copies based on demand, ensuring that the library can meet the needs of borrowers.

---
## Related work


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
