# Important information for Deadline 5

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4.

In addition, you must include an auxiliary service that interacts with your API (and possibly the client).

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 26 points)</strong>
</summary>

<bloquote>
You can get a maximum of 26 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client

## Client application description

### Overview

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>

</bloquote>

</details>

---

:pencil2: _Write here your application description_

Overview: Our client application is a chat platform designed to facilitate seamless communication between users in real-time. facilitate real-time and asynchronous messaging. This API is essential for implementing features like one-to-one chats, group chats, and real-time notifications.

The goals of the application:

- User-friendly communication: We aim to provide users an intuitive interface for seamless communication through private and group messaging.
- Real-time interaction: Enable instant messaging and notifications, ensuring timely updates on chat activities.
- Comprehensive contact management: Allow users to manage their contacts and chat groups efficiently.
- Secure authentication: Incorporate robust authentication mechanisms to ensure user data and communication security.

The reasons why our application is user-attractive:

- Ease of Use: The application features a user-friendly interface, accessible to all users.
- Feature-Rich: Supports group chats, private messages, and real-time updates for various communication needs.
- Security: Strong authentication and data protection measures ensure user confidence in data security.
- Flexibility: Suitable for both personal and professional communication with one-on-one and group interactions.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

:pencil2: _Draw your diagram here including a discussion of use cases_

Functional requirements:

1. Login:

- User can login to the app using their credentials (email and password).
- API endpoint: `POST /auth/login`

2. Signup:

- New users can create an account.
- API endpoint: `POST /auth/signup`

3. View Users:

- Description: Allows users to view the list of all users.
- API endpoint: `GET /users`

4. Add User (Admin Only):

- Allows admin to add a new user.
- API endpoint: `POST /users`

5. Update User (Admin Only):

- Allows an admin to update a user's information.
- API endpoint: `PUT /users/:id`

6. Delete User (Admin Only):

- Allows an admin to delete a user.
- API endpoint: `DELETE /users/:id`

7. View Specific User:

- Allows users to view the details of a specific user.
- API endpoint: `GET /users/:id`

8. View All Chat Rooms:

- Allows users to view the list of all chat rooms.
- API endpoint: `GET /chats`

9. Create Chat Room:

- Allow users to create new chat rooms.
- API endpoint: `POST /chats`

10. Update Chat Room:

- Allows users to update the details of a chat room.
- API endpoint: `PUT /chats/:id`

11. Delete Chat Room:

- Allows users to delete a chat room.
- API endpoint: `DELETE /chats/:id`

12. View Specific Chat Room:

- Allows users to view the details of a specific chat room.
- API endpoint: `GET /chats/:id`

13. View Groups:

- Description: Allows users to view the list of all groups.
- API endpoint: `GET /groups`

14. Create Group:

- Allows users to create a new group.
- API endpoint: `POST /groups`

15. Update Group:

- Allows users to update the details of a group.
- API endpoint: `PUT /groups/:id`

16. Delete Group:

- Allows users to delete a group.
- API endpoint: `DELETE /groups/:id`

17. View Specific Group:

- Allows users to view the details of a specific group.
- API endpoint: `GET /groups/:id`

18. View Messages:

- Allows users to view the list of all messages.
- API endpoint: `GET /messages`

19. Send Message:

- Allows users to send a new message.
- API endpoint: `POST /messages`

20. Send Message to Chat:

- Allows users to send a new message to a chat.
- API endpoint: `POST /chats/:id/message`

21. Update Message:

- Allows users to update the content of a message.
- API endpoint: `PUT /messages/:id`

22. Delete Message:

- Allows users to delete a message.
- API endpoint: `DELETE /messages/:id`

23. View Specific Message:

- Allows users to view the details of a specific message.
- API endpoint: `GET /messages/:id`

Use-case diagram:
![Use-case diagram](./uploads/Chatapp%20use%20case.png)

---

## Client design

### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://www.hostinger.com/tutorials/best-wireframing-tools">https://www.hostinger.com/tutorials/best-wireframing-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

:pencil2: _Add your diagrams here_

Here is the paper prototype of our client UI designed before implementing:
![Paper prototype](./uploads/paperprototype.jpg)

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2: _Add your diagrams here_

Here is the screen workflow of our client UI:
![Screen workflow](./uploads/Workflow.png)

---

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: _Implement your client and include a few screenshots of the final version of the client to show that meets the requirements_

Here are the screenshots of the final version of the client:

- Register page
  ![register](./uploads/register.jpg)
- Login page
  ![login](./uploads/login.jpg)
- Home page after login successfully
  ![alt text](./uploads/homepage.jpg)
- Create a group chat
  ![alt text](./uploads/create%20group0.jpg)
  ![alt text](./uploads/create%20group.jpg)
- Sending a text message
  ![alt text](./uploads/send%20text.jpg)

---

# Auxiliary Service

## Service description

### Overview

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.).

</bloquote>

</details>

---

:pencil2: _Write your description here_

We didn't use auxiliary services.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: _Put your diagram here_

---

## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: _Do not need to write anything here. Implement your service_

---

## Resources allocation

|                       **Task**                       | **Student** | **Estimated time** |
| :--------------------------------------------------: | :---------: | :----------------: |
|                    Documentation                     |    Hung     |      7 hours       |
|      Code the front-end part and integrate APIs      |    Saim     |      8 hours       |
| Fix the api routes based on last delivery's feedback |   Toseef    |      3 hours       |
