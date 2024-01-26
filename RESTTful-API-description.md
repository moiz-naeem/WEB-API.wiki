# RESTful API description

## Overview


The Librarian API serves the needs of the people interested in books. 
As is obvious from it's name, it acts as a librarian, but a smart one, and facilitates the storage and retrieval of detailed information for each book in the libraries in the system. The information includes metadata such as title, author, and availability status.
In broader imaginary system, this API could exist as part of an online learning platform, like Moodle, where educators and students want to know about the availability of certain books in the course's requirements; the book search could be embedded on a web page, so the book's status can be displayed right next to the book mentioned on a page.

---


## Main concepts and relations


The API allows the users to send queries regarding a book that they are looking for. Books can be searched based on their title, author, release date and subject. The book data is retrieved from the system's own database.

The API can return full details of the book, including the book's title, author, availability status and which libraries hold copies of the book.

The API can also be queried for a simplified version of the book's status, which can then be displayed as part of a web page or some other application.

Users / client applications can contact the API for info on the books in the database. Only registered users can update the book information into the database, but anonymous users can still use the book search API without having to log in.

![](https://raw.githubusercontent.com/moiz-naeem/WEB-API/main/LibrarianAPI.drawio.png)
---

## API uses


The Book Search Application is a client that uses the Librarian API to provide users with a seamless experience in finding and exploring books.
Books can be searched based on their title, author, release date and subject. The client uses the API's query functionality to retrieve information about the searched books or the books written by the author. The client uses book's status metadata retrieved through the query to keep the users informed about the location of the book they are interested in.

The API allows for users with the right credentials to update book information in the database, using REST calls.

The API can also be queried for a simplified version of the book's status, which can then be displayed as part of a web page or some other application.

---
## Related work

The Google Books API allows developers to access the vast collection of books and related information available. It provides functionalities such as searching for books, retrieving book details, and accessing book reviews. Users can find information about book titles, authors, publication dates, and more. The Google Books API can be classified as a CRUD REST API because it supports Create, Read, Update, and Delete operations. A client that uses the Google Books API is the Goodreads website. Goodreads uses the Google Books API to allow users to search for books, view book details, and access reviews.

Finna API provides a way to perform searches to the materials that organization participating in the Finna system are hosting. These organization consist of public libraries, archives and museums. Material types are varied, they can be books, articles, images, physical objects, videos, maps, audiobooks, etc. API is read only. Some clients use the API to find [images related to some keyword](https://finto.fi/koko/en/page/p31083), some just randomly serve images in a interesting context such [memory game](http://natlibfi.github.io/NDL-VuFind2/api/memory-game.html) or [slide show](http://natlibfi.github.io/NDL-VuFind2/api/demo.html).

Open Library Search API is used to search books and book metadata, from the books in the Open Library catalog. Data returns, information about both works and editions of the books; author ID and images; book availability. Sorting options are also provided based on ratings, publication date, number of editions.

---


## Resources allocation

| Task                   | Students         | Estimated Time |
|------------------------|------------------|-----------------|
| Design API Structure   | Moiz & Mikki     | 10h each        |
| Implement API Endpoints| Santeri & Moiz   | 13h each        |
| Database Integration   | Mikki & Moiz     | 15h each        |
| Testing                | Santeri & Mikki  | 10h each        |
| Documentation          | Santeri          | 12h             |