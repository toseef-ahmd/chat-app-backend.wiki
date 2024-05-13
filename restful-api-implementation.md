# Important information for Deadline 3

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment.

</bloquote>

</details>

---

:pencil2: _List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning_

|      Resource name      |       Resource url        |                 Resource description                 |   Supported Methods    | Implemented |
| :---------------------: | :-----------------------: | :--------------------------------------------------: | :--------------------: | :---------: |
|     Authentication      |           /auth           |            User authentication endpoints             |          POST          |     Yes     |
|          Login          |        /auth/login        |                 User login endpoint                  |          POST          |     Yes     |
|         Signup          |       /auth/signup        |                 User signup endpoint                 |          POST          |     Yes     |
|          Users          |          /users           |                   User management                    | GET, POST, PUT, DELETE |     Yes     |
|       Single User       |         /user/:id         |        Get, update, or delete a specific user        |    GET, PUT, DELETE    |     Yes     |
|     User by UserID      |       /user/:userID       |            Get a user by their unique ID             |          GET           |     Yes     |
|          Chats          |          /chats           |                 Chat room management                 |   GET, POST, DELETE    |     Yes     |
|       Single Chat       |        /chats/:id         |        Get, update, or delete a specific chat        |    GET, PUT, DELETE    |     Yes     |
|         Groups          |          /group           |                   Group management                   | GET, POST, PUT, DELETE |     Yes     |
|      Single Group       |        /group/:id         |       Get, update, or delete a specific group        |    GET, PUT, DELETE    |     Yes     |
|    Messages in group    |   /group/:id/messages/    |            Message management of a group             |   GET, POST, DELETE    |     Yes     |
| Single Message in group | /group/:id/messages/:m_id | Get, update, or delete a specific message in a group |    GET, PUT, DELETE    |     Yes     |
|    Messages in chat     |    /chat/:id/messages/    |             Message management of a chat             |   GET, POST, DELETE    |     Yes     |
| Single Message in chat  | /chat/:id/messages/:m_id  | Get, update, or delete a specific message in a chat  |    GET, PUT, DELETE    |     Yes     |

---

## Basic implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail).
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---

:pencil2: _You do not need to write anything in this section, just complete the implementation._

---

### RESTful API testing

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---

:pencil2: _Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests._

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

:pencil2: _Write your text here_

Our API meets the REST principles of Addressability, Uniform interface, and Statelessness:

### Addressability:

Our API ensures addressability by assigning unique URIs (Uniform Resource Identifiers) to each resource. For instance:

- `/users` is where you find user resources
- `/chats` is dedicated to chat room resources
- `/groups` is where group resources reside

These distinct URIs allow clients to access and manipulate resources individually, maintaining clarity and organization.

### Uniform interface:

We've stuck to the uniform interface principle by offering a consistent method for clients to interact with resources. Here's how:

- **HTTP Methods**: We rely on standard HTTP methods (GET, POST, PUT, DELETE) to carry out CRUD (Create, Read, Update, Delete) operations on resources. For example:
  - `GET /users` retrieves user lists
  - `POST /users` adds new users
  - `PUT /users/:id` updates a specific existing user data
  - `DELETE /users/:id` removes a specific user
- **Resource-based URIs**: Our URIs reflect resource hierarchy, like `/users/:id` denoting a specific user by their unique ID.
- **HTTP Status Codes**: We utilize common HTTP status codes to signal request outcomes, such as 200 for success, 404 for resource not found, and 500 for server errors.

### Statelessness:

Our API operates without maintaining client state between requests. Each request contains all necessary information for the server to process it, ensuring no reliance on server-side sessions. This is accomplished by:

- **No server-side sessions**: Our API doesn't depend on server-side sessions to preserve client state. Instead, every request carries essential information like authentication tokens or resource identifiers.
- **Client-managed state**: Clients are tasked with managing their state, such as authentication tokens, which they include in each request.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: _Write your text here_

We haven't utilized URL converters in our API implementation.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: _Write your text here_

In our application, we have utilized DTOs (Data Transfer Objects) with class-validator for input validation rather than JSON schema validation. The decision to use class-validator was based on its simplicity, robustness, and seamless integration with the NestJS framework.

Our DTOs, such as the "UpdateUserDto" and "CreateUserDto," define the structure of incoming data payloads and specify validation rules for each field. For example, in the "UpdateUserDto," we validate fields like email, password, firstName, lastName, username, profilePicture, and status using class-validator decorators such as "@IsEmail," "@IsString," "@IsUrl," and "@IsEnum."

Through the use of DTOs and class-validator, we maintain data integrity and consistency by enforcing validation rules on incoming data payloads. Each DTO is tailored to the specific requirements of its corresponding endpoint, ensuring that only valid data is accepted by our API.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: _Write your text here_

Currently, our API does not implement server-side caching.

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: _Write your text here_
Our authentication scheme revolves around JSON Web Tokens (JWT), providing a stateless and secure method for authenticating users in our API.In details:

1. **JWT Implementation**:

   - When a user successfully logs in or signs up, our API issues a JWT containing the user's information and a timestamp.
   - This JWT is signed using a secret key, ensuring its integrity and authenticity.
   - The client includes this JWT in the `Authorization` header of subsequent requests to access protected resources.
   - Upon receiving a request, the API uses the `JwtStrategy` in auth middleware to validate the JWT and extract user information from the token payload.

2. **Authentication Requirements for Resources**:

   - Each resource in our API has different authentication requirements based on its sensitivity and access control policies:
     - **User Resource**: Authentication is required for all operations (e.g., getting user details, updating user information).
     - **Chat Resource**: Authentication is required to view or interact with chats.
     - **Group Resource**: Authentication is required for group-related operations.
     - **Message Resource**: Authentication is required for sending or retrieving messages.

3. **Reasoning for Decisions**:

   - We chose JWT-based authentication due to its stateless nature, scalability, and flexibility.
   - JWTs allow us to securely transmit user information between the client and server without the need for session storage or database lookups.
   - The expiration time of JWT tokens (set to 2 hours in our configuration) balances security and usability, ensuring that tokens expire relatively quickly to mitigate the risk of token leakage or misuse.

4. **API Key Distribution Plan**:
   - While our current implementation focuses on JWT-based authentication, we plan to incorporate API keys for additional security and access control measures.
   - API keys will be generated for registered clients or users and securely distributed via secure channels.
   - Clients will include these API keys in their requests as an additional layer of authentication and authorization.

---

## Resources allocation

|                    **Task**                    | **Student** | **Estimated time** |
| :--------------------------------------------: | :---------: | :----------------: |
| api and testing for auth, user, chat, messages |   Toseef    |      15 hours      |
|        api for group and documentation         |    Hung     |      10 hours      |
