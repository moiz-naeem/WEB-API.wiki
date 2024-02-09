# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design


![database schema picture](https://raw.githubusercontent.com/moiz-naeem/WEB-API/main/misc/db_schema.png)


<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

The User table holds key information about the system's users. The users can have zero to multiple libraries. If they borrow books from other users' libraries, this will be reflected in the Book table's borrower_id.

The Book table keeps track of each book's current status. It is connected to Work table, which holds information about different books, so there is no need to save info such as book cover to multiple places. The validity start and end dates can be used to keep track of how long the book is meant to be in it's current status, but we are not storing history information of the status.

The Work table stores book information which doesn't change and can be shared between many copies of the same work (=in real world there are multiple printed copies of a book).

The Library table tells us where books are located and how the library can be contacted. All libraries must have one main owner (a user), but the library's contact information can point anywhere, allowing the use of shared email addresses and work phones.




### User
|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Links**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:-------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
| id | integer | | | primary key | |
| first_name | varchar | | first name of user | not null, unique | | 
| last_name | varchar | | last name of the user | not null, unique | | 
| email | varchar | valid email address | email of the user| not null, unique | |

### Library
|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Links**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:-------:|
| id | integer | | | primary key | |
| name | varchar | | name of the library | not null, unique | | 
| address_line_1 | varchar | | | | |
| address_line_2 | varchar | | | | |
| city | varchar | | | | |
| country | varchar | valid country code | | | |
| postal_code | varchar | valid postal code | | | |
| contact_email | varchar | valid email address | | not null, unique || |
| contact_phone | varchar | valid phone number | | | |
| owner_id | integer | | | not null | fk User.id|

### Book
|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Links**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:-------:|
| id | integer | | | primary key | |
| status | integer | enum | status of the book, only allows specific values (available to borrow, borrowed, private, removed, on hold) | not null | |
| notes | varchar | | user defined notes for book | | |
| condition | varchar | | rating of the books condition | | |
| validity_start | datetime | | datetime when book was borrowed | | |
| validity_end | datetime | | datetime when book is due | | |
| work_id | integer | | id of work that book is| not null | fk Work.id |
| library_id | integer | | id of library where book is | | fk Library.id |
| borrower_id | integer | | id of user who has borrowing the book | | fk User.id |

### Work
|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Links**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:-------:|
| id | integer | | | primary key| |
| title | varchar | | title of work | not null | |
| author | varchar | valid name| author of the work | not null | |
| cover | varchar | URL | URL to cover image | | |
| isbn | varchar | valid isbn | international standard book number| | |

![Database Schema](https://raw.githubusercontent.com/moiz-naeem/WEB-API/main/misc/db_schema.png)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

Database used is SQLite.

### Requirements
* SQLAlchemy
* Flask
* Flask-SQLAlchemy

To install depencies run to following line.
```
pip install -r requirements.txt
```
---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 