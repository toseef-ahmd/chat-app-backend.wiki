# Important information for Deadline 2

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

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

Our database has totally 4 entities:

1. Entity **users**

- Description: Represents a user in the system.
- Attributes:
  | **Name** | **Type** | **Restrictions** | **Description** | **Characteristics** | **Links** |
  | :-------------------: | :------------: | :---------------------------: | :--------------------------: | :-------------------: | :-------------------: |
  | \_id | ObjectId | | MongoDB-generated unique identifier for the user | Unique | Primary key |
  | username | string | unique, required | user's username | Unique | |
  | password | string | required | user's password | | |
  | email | string | unique, required | user's email | Unique | |
  | firstName | string | | user's first name | | |
  | lastName | string | | user's last name | | |
  | avatar | string | | URL or path to user's avatar | | |
  | status | string | online, offline, typing (enum) | user's current status | Required, default: 'offline' | |
  | friends | array of ObjectId (ref: 'user') | | Array of user objects representing the user's friends | | Foreign key referencing 'user' collection |

2. Entity **chats**

- Description: Represents a chat in the system, which can be either direct or group.
- Attributes:
  | **Name** | **Type** | **Restrictions** | **Description** | **Characteristics** | **Links** |
  | :---------: | :------------: | :----------------------------: | :--------------------------: | :-------------------: | :-------------------: |
  | \_id | ObjectId | | MongoDB-generated unique identifier for the chat | Unique | Primary key |
  | type | string | direct, group (enum) | Type of chat (direct or group) | Required | |
  | members | array of ObjectId (ref: 'user') | required if type is direct | Array of user objects representing chat members | Required if type is direct | Foreign key referencing 'user' collection |
  | messages | array of ObjectId (ref: 'message') | default: [] | Array of message objects in the chat | | Foreign key referencing 'message' collection |
  | group | ObjectId | required if type is group | Reference to the associated group | Required if type is group | Foreign key referencing 'group' collection |

3. Entity **groups**

- Description: Represents a group in the system.
- Attributes:
  | **Name** | **Type** | **Restrictions** | **Description** | **Characteristics** | **Links** |
  | :----------------: | :------------: | :----------------------------: | :--------------------------: | :-------------------: | :-------------------: |
  | \_id | ObjectId | | MongoDB-generated unique identifier for the group | Unique | Primary key |
  | groupName | string | required | Name of the group | Required | |
  | members | array of ObjectId (ref: 'user') | | Array of user objects representing group members | | Foreign key referencing 'user' collection |
  | createdBy | ObjectId | | Reference to the user who created the group | | Foreign key referencing 'user' collection |
  | createdAt | Date | default: Date.now | Date and time when the group was created | Default value: current date and time | |
  | groupDescription | string | | Description or additional information about the group | | |

4. Entity **message**

- Description: Represents a message in the system.
- Attributes:
  | **Name** | **Type** | **Restrictions** | **Description** | **Characteristics** | **Links** |
  | :---------: | :------------: | :----------------------------: | :--------------------------: | :-------------------: | :-------------------: |
  | \_id | ObjectId | | MongoDB-generated unique identifier for the message | Unique | Primary key |
  | sender | ObjectId | required | Reference to the user who sent the message | Required | Foreign key referencing 'user' collection |
  | content | string | required | Text content of the message | Required | |
  | sentAt | Date | default: Date.now | Date and time when the message was sent | Default value: current date and time | |
  | type | string | read, unread (enum) | Type of message (read or unread) | Required, default: 'unread' | |
  | seenBy | array of ObjectId (ref: 'user') | required | Array of user objects representing users who have seen the message | Required | Foreign key referencing 'user' collection |

:pencil2: _Do not forget to include a diagram presenting the relations_

Here is the figure illustating Entity Relationship Diagram (ERD), which is generated using Moon Modeler - a database design tool for noSQL databases like MongoDB that helps draw ERD and generate scripts for the model:

![figure](uploads/ERD.png)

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

:pencil2: _You do not need to write anything in this section, just complete the implementation._

---

## Resources allocation

| **Task**                                    |        **Student**         | **Estimated time** |
| :------------------------------------------ | :------------------------: | :----------------: |
| - Task 1: Database Design and Main Entities | Hung Trinh & Mazen Hassaan |      5 hours       |
| - Task 2: Database Implementation           | Saim Akhtar & Toseef Ahmed |      5 hours       |
| - Task 3: Review and Coordination           |        All Students        |      3 hours       |
