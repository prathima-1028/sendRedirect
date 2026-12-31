# SendRedirect Demo – Java Servlet

## Project Description
A simple Java Dynamic Web Application demonstrating the `sendRedirect()` method in Java Servlets.

The application accepts a username through an HTML login form. The LoginServlet processes the submitted username and redirects the browser to another servlet (WelcomeServlet), passing the username through a URL query parameter.

## Technologies Used
- Java
- Java Servlets
- HTML
- Apache Tomcat 9
- Eclipse IDE

## Project Structure
```text
SendRedirect/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── ds/
│       │           ├── LoginServlet.java
│       │           └── WelcomeServlet.java
│       └── webapp/
│           └── index.html
├── .gitignore
└── README.md
```

## How It Works

1. The user enters a username in the login form.
2. The form submits the username to `LoginServlet` using the POST method.
3. LoginServlet retrieves the username using `request.getParameter()`.
4. The `response.sendRedirect()` method redirects the browser to the WelcomeServlet.
5. The username is passed through a URL query parameter.
6. WelcomeServlet retrieves the username from the new request.
7. A personalized welcome message is displayed.

## Servlet Mapping

**LoginServlet**
```java
@WebServlet("/login")
```

**WelcomeServlet**
```java
@WebServlet("/welcome")
```

## Important Concept: sendRedirect()

```java
response.sendRedirect("welcome?user=" + user);
```

- Sends a redirect response to the browser.
- The browser creates a new HTTP request.
- The URL changes to the redirected destination.
- The original request object is not reused.
- Data can be passed through URL query parameters.

## Example

**Input:**

Username: Prathima

**Output:**

```text
Welcome, Prathima!

You were redirected here by the browser.
```

## How to Run

1. Clone the repository:
   ```bash
   git clone <your-repository-url>
   ```
2. Import the project into Eclipse IDE.
3. Configure Apache Tomcat 9.
4. Run the project on the server.
5. Open the login HTML page in your browser.
6. Enter a username and click Login.
7. Observe the browser redirect to the WelcomeServlet.

## Concepts Practised
- HTML Forms
- HTTP GET and POST methods
- Java Servlets
- `doPost()` and `doGet()`
- `request.getParameter()`
- `response.sendRedirect()`
- HTTP Redirect
- URL Query Parameters
- Client-side redirection

## Author
Prathima Koyilada

GitHub: https://github.com/prathima-1028
