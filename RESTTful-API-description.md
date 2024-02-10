# Important information for Deadline 1

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** _(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))_

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description

## Overview

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later.

A really short version of an overview for the RESTful Web API could be:

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: _Write your description here_

# Overview of the Chat Application Web API

## Introduction to the API

The chat application Web API is a sophisticated platform designed to facilitate real-time and asynchronous messaging. This API is essential for implementing features like one-to-one chats, group chats, and real-time notifications. It serves as a vital component within a broader digital communication ecosystem.

## Core Functionalities

The API's primary functions include managing user profiles, handling message transmissions, overseeing group chats, and implementing real-time notifications. It enables users to engage in private or group conversations seamlessly and ensures timely updates on chat activities.

# Architecture and Integration

## System Architecture

Built on Node.js for the backend, this API excels in managing real-time data and handling concurrent connections. The frontend is developed using React, providing a dynamic and user-friendly interface. The architecture is scalable and robust, catering to an increasing user base and data volume.

## Integration in Larger Systems

The API is designed for flexible integration into various platforms, making it a versatile component for diverse systems. In corporate environments, it could enhance collaboration tools, while in educational settings, it could be linked with learning management systems to facilitate interactions.

# Database Design and Main Entities

## Database Entities

The database for this API encompasses key tables:

**Users:** Contains user details like usernames, passwords, and profile information.

**Messages:** Stores message content, sender and receiver details, timestamps, and read/unread status.

**Groups:** Holds information about chat groups, including names, member lists, and settings.

**Chats:** Links users or groups to their message histories, maintaining individual chat records.

# Technologies Used

### Nest.js

Nest.js is selected as the primary backend framework. Known for its efficiency and scalability, it provides a robust structure for building server-side applications. Its compatibility with TypeScript enhances code reliability and maintainability.

### React.js

For the frontend, React.js is used for its ability to create dynamic and responsive user interfaces. Its component-based architecture allows for efficient development and easy maintenance of the application's UI.

### WebSockets

WebSockets are crucial for enabling real-time bi-directional communication between clients and servers. This technology is essential for implementing features like instant messaging and live notifications in the chat application.

### RabbitMQ

RabbitMQ is employed as a message broker to handle communication between different services in a decoupled manner. It ensures reliable message delivery and is instrumental in managing the asynchronous communication needs of the application.

### MongoDB

MongoDB, a NoSQL database, is the chosen database for its schema-less nature, allowing flexibility in data storage. It excels in handling large volumes of unstructured data, which is typical in chat applications.

This combination of technologies — Nest.js, React.js, WebSockets, RabbitMQ, and MongoDB — provides a solid foundation for a high-performance, scalable, and efficient chat application.

---

## Main concepts and relations

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be:

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it.

</bloquote>

</details>

---

:pencil2: _Write your text here and draw the diagram_

### Discription of main concepts:

#### User:

- the APIs permits user to register on the chat application.
- contains basic information such as username, profile picture, and online status.
- may have additional details like bio, preferences, and notification settings.
- can send messages to the chat or group chat.
- can make friends with other users.
- have status that indicates the online or offline status.

#### Group Chat:

- involve multiple participants.
- contains information about group members
- roles (3 roles: member that can seen and send messages to group, moderator that can add new members to group or remove members, group owner that can set role for members and add or remove members).

#### Message:

- contains the actual text content, sender, timestamp.

#### Notification:

- includes details like the type of notification, source (e.g., new message, friend request), and timestamp.

#### Friend/Contact:

- Contains details about the relationship, such as friend requests, pending invitations, and blocked users.

### Diagram that shows the relationship among concepts:

## ![Alt text](./uploads/PWP_ERD.png)

## API uses

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

### Client: Web-Based Messaging Application

#### Functionality:

The web-based messaging application enables users to send and receive messages, participate in group chats, and manage their contacts using a web browser.

How it uses the Web API:

#### User Authentication:

The web app utilizes the Web API for user authentication, ensuring secure access to the messaging service. Users log in through the web app, and the authentication details are verified by the backend server through the Web API.

#### Message Interaction:

When a user sends a message, the web app communicates with the backend server via the Web API to submit the message data. Similarly, when a user wants to view their messages or check for new ones, the web app uses the Web API to request and receive the relevant message data from the server.

#### Real-time Updates:

Through the Web API, the web app establishes and maintains a WebSocket connection with the backend server to receive real-time updates on new messages, ensuring an interactive and responsive user experience.

#### Contact Management:

The web app uses the Web API to manage user contacts, such as adding or removing contacts, retrieving contact lists, and updating contact information.

### Service: Backend Chat Server

#### Functionality:

The backend chat server is responsible for managing user accounts, storing and retrieving messages, handling real-time communication, and providing a reliable infrastructure for the web-based chat application.

How it uses the Web API:

#### User Authentication:

The server exposes Web API endpoints for user authentication, enabling the web app to securely authenticate users during the login process.

#### Message Processing:

When the web app sends a message, the server processes the message data received through the Web API, stores it in the database, and serves it to the recipient when requested. Message retrieval and submission are done through Web API endpoints.

#### Real-time Communication:

The server uses WebSockets or a similar technology through the Web API to establish and maintain connections with web clients, allowing for real-time communication and immediate delivery of new messages.

#### Contact Management:

The server provides Web API endpoints for managing user contacts, allowing the web app to perform operations such as adding, removing, or updating contact information.

## Related work

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

:pencil2: One great example of an API that resembles the functionality provided by our proposed API is **SendBird API**. SendBird is a powerful messaging platform that provides APIs for implementing chat, messaging, and real-time features. It supports one-on-one and group messaging, as well as various chat-related functionalities like file sharing, push notifications and more. With regards to real-time messaging. This is essential for building chat applications, in-app messaging, and other real-time communication features and this is very much similar to what we're trying to achieve in our API.
SendBird also provides user authentication and management, allowing the capability to securely identify and manage users within an application ensuring that only authorized users can access the messaging features. In addition, the API supports the exchange of rich media content, including images, videos, and files which is crucial for enhancing user engagement and providing a more dynamic messaging experience.

The SendBird API is classified as a messaging API, and more specifically, it falls under the category of Real-Time Communication and Chat APIs. When it comes to the architectural style or type, it aligns with a combination of RESTful principles and WebSocket-based communication:

1. **RESTful Principles:** SendBird API has RESTful aspects, especially in terms of resource-based URLs, HTTP methods (GET, POST, PUT, DELETE), and the use of standard HTTP status codes. For example, you can create, retrieve, update, and delete resources such as users, channels, and messages using HTTP methods.

2. **WebSocket Communication:** While RESTful principles are evident, the real-time aspects of SendBird, such as instant messaging and notifications, are often facilitated through WebSocket communication alongside the RESTful aspects. WebSocket is a communication protocol that provides full-duplex communication channels over a single TCP connection, allowing for real-time bidirectional communication.

SendBird successfully incorporates RESTful principles for certain operations, especially those related to CRUD (Create, Read, Update, Delete) operations on resources like users and channels. However, it leverages WebSocket communication to achieve real-time features, making it a hybrid API that combines RESTful and WebSocket-based approaches. This combination provides developers both the benefits of RESTful interactions and the efficiency of real-time communication in their applications.

Examples of a client that uses SendBird API would be:

1. **Online Marketplaces:** Companies building platforms for buying and selling goods or services often use SendBird to facilitate communication between buyers and sellers.
2. **Gaming Platforms:** Online gaming platforms use SendBird to implement in-game chat, group chats, and real-time communication between players.
3. **Healthcare Apps:** Healthcare applications utilize SendBird for secure messaging and real-time communication between patients, healthcare providers, and support staff.

---

## Resources allocation

| **Task**                                             | **Student**                 | **Estimated time** | **Real time** |
| :--------------------------------------------------- | --------------------------- | :----------------: | :-----------: |
| **Deliverable 1 - Project Plan**                     |
| - Task 1: API overview                               | Toseef Ahmed                |      2 hours       |    3 hours    |
| - Task 2: Main Concepts and Relations Diagram        | Hung Trinh                  |      3 hours       |    3 hours    |
| - Task 3: API uses                                   | Saim Akhtar                 |      4 hours       |    3 hours    |
| - Task 4: Related work                               | Mazen Hassaan               |      3 hours       |    3 hours    |
| - Task 5: Review and Coordination                    | All Students                |      2 hours       |    1 hour     |
| **Deliverable 2 - Database**                         |
| - Task 6: Database Design and Main Entities          | Hung Trinh & Mazen Hassaan  |      5 hours       |               |
| - Task 7: API Implementation - Database Integration  | Saim Akhtar & Toseef Ahmed  |      5 hours       |               |
| - Task 8: Review and Coordination                    | All Students                |      5 hours       |               |
| **Deliverable 3 - API Implementation**               |
| - Task 9: API Implementation - User Management       | Toseef Ahmed                |      8 hours       |               |
| - Task 10: API Implementation - Message Handling     | Hung Trinh                  |      7 hours       |               |
| - Task 11: API Implementation - Group Chat           | Mazen Hassaan               |      5 hours       |               |
| - Task 12: API Implementation - Real-time Updates    | Saim Akhtar                 |      5 hours       |               |
| - Task 13: API Implementation - Contact Management   | Toseef Ahmed & Hung Trinh   |      5 hours       |               |
| - Task 14: Review and Coordination                   | All Students                |      10 hours      |               |
| **Deliverable 4 - API Documentation and Hypermedia** |
| - Task 15: Documentation - User Guide                | Mazen Hassaan               |      7 hours       |               |
| - Task 16: Documentation - API Reference             | Saim Akhtar                 |      6 hours       |               |
| - Task 17: Hypermedia Integration                    | Toseef Ahmed & Hung Trinh   |      2 hours       |               |
| - Task 18: Review and Coordination                   | All Students                |      5 hours       |               |
| **Deliverable 5 - API Use**                          |
| - Task 19: API Integration in Web App                | Toseef Ahmed                |      12 hours      |               |
| - Task 20: API Integration in Backend Server         | Hung Trinh                  |      12 hours      |               |
| - Task 21: Testing and Debugging                     | Mazen Hassaan & Saim Akhtar |      6 hours       |               |
| - Task 22: Review and Coordination                   | All Students                |      5 hours       |               |
| **Final Deliverable - Reflection and Feedback**      |
| - Task 23: Reflection and Feedback                   | All Students                |      15 hours      |               |
