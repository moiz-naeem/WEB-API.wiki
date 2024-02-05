# RESTful API description

## Overview



The Librarian API serves the needs of people interested in books. As is obvious from its name, it acts as a librarian, but a smart one, and works as a smart assistant for books. It facilitates the storage and retrieval of detailed information for each book in the libraries in the system, reducing the number of visits to your local library to find out whether the book is available or not. You can use this API from your home to get all the information you need, including metadata such as title, author, and availability status. In a broader imaginary system, this API could exist as part of an online book discussion and suggestion forum where people, after finding the book according to their taste and need, can search for the book in their area using the Librarian API.


---


## Main concepts and relations


The API provides a user-friendly way for people to search for books they want. It keeps track of information about different libraries and the books they have. Each library is described by its name, location, operating hours, and the books it contains. Every book comes with important details like its ID, title, author, location, and availability status. To explore the books, users need to create an account, including a username, ID, and email. All user information is securely stored in the database. Users can then send queries to find a book or, if the book is available, reserve it. When a user reserves a book, the book's status changes to "borrowed," and it's linked to the user's account who borrowed it. This way, the API helps users easily discover and borrow books they are interested in.

![](![](https://github.com/moiz-naeem/WEB-API/blob/main/API_model.jpg)

---

## API uses

An online learning platform like Moodle could leverage the Librarian API to enhance its course material accessibility for both educators and students. In this scenario, the service aims to provide a seamless experience for users seeking information about the relevant course material for their courses. By integrating the Librarian API, Moodle can directly link the course books with the course, enabling all enrolled students to access information regarding course books directly within the platform. Additionally, educators can recommend new books related to the course within the Moodle environment. For example, when educators design course content or recommend textbooks, they can directly link the new material/book with the course using the Librarian API.

One service that the Librarian API could provide is real-time alerts when a book is reserved for too long, indicating that the demand for the book is higher than the number of available copies. By integrating an automated online ordering system, the API could compare the data on the availability of all the books and automatically order additional copies based on demand, ensuring that the library can meet the needs of borrowers.

---
## Related work

The Google Books API allows developers to access the vast collection of books and related information available. It provides functionalities such as searching for books, retrieving book details, and accessing book reviews. Users can find information about book titles, authors, publication dates, and more. The Google Books API can be classified as a CRUD REST API because it supports Create, Read, Update, and Delete operations. A client that uses the Google Books API is the Goodreads website. Goodreads uses the Google Books API to allow users to search for books, view book details, and access reviews.

Finna API provides a way to perform searches to the materials that organization participating in the Finna system are hosting. These organization consist of public libraries, archives and museums. Material types are varied, they can be books, articles, images, physical objects, videos, maps, audiobooks, etc. API is read only. Some clients use the API to find [images related to some keyword](https://finto.fi/koko/en/page/p31083), some just randomly serve images in a interesting context such [memory game](http://natlibfi.github.io/NDL-VuFind2/api/memory-game.html) or [slide show](http://natlibfi.github.io/NDL-VuFind2/api/demo.html).

Open Library Search API is used to search books and book metadata, from the books in the Open Library catalog. Data returns, information about both works and editions of the books; author ID and images; book availability. Sorting options are also provided based on ratings, publication date, number of editions.

---


## Resources allocation

| Task                   | Students         | Estimated Time |
|------------------------|------------------|-----------------|
| Meeting                | All              | 2h              |
| Repo and Wiki Setup    | Moiz             | 0.5h            |
| Writing main concepts  | Santeri          | 0.5h            |
| Overview and API uses  | Mikki & Moiz     | 2h each         |
| Related APIs search    | Santeri & Mikki  | 1h each         |
