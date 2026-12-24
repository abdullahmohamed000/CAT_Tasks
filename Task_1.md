# Web Application Basics

## Web Application Overview

- **Frontend**
  Responsible user interact.
  - HTML (Hypertext Markup Language) is foundational of web applications. It set instructions tells the browser what to show on the page.
  - CSS (Cascading Style Sheets) describes a standard appearance (colours , types of text , layouts). 
  - JS (JavaScript) enables more complex activity in the web browser.

- **Backend**
  You don’t see within a web browser but important for the web application.
  - Database stored and modified and retrieved data.
  - There are many other Infrastructure components underpinning Web Applications (web servers , application servers , storage , networking devices).
  - WAF (Web Application Firewall) optional component for web applications. It helps filter out dangerous requests away from the Web Server and provides an element of protection.

![Web Application Overview](https://raw.githubusercontent.com/abdullahmohamed000/CAT_Tasks/refs/heads/main/Web%20Application%20Overview.png)

---
## Uniform Resource Locator

Uniform Resource Locator (URL) is web address

![URL](https://github.com/user-attachments/assets/1bff56ce-e29b-48f8-81fe-f3dbbfeeb634)

- **key components**
- **Scheme** protocol used to access the website (HTTP , HTTPS)
- **User** username and password to log in website. But not safe because other people see information (not used today).
- **Host/Domain** most important part of the URL and domain name unique. These fake domains are often used in phishing attacks (Typosquatting).
- **Port** port number helps direct your browser to the right service on the web server (80 for HTTP , 443 for HTTPS)
- **Path** show page or file on the server. Websites need to secure paths to make sure only authorised users can access sensitive resources.
- **Query String** starts with question mark (?) used for search terms or form inputs. users can modify. important to handle them securely to prevent attacks injections.
- **Fragment**  start hash symbol (#) helps point to a specific section of a webpage. . Users can modify. important to check and clean up any data here to avoid issues injection attacks.

![Uniform Resource Locator](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Uniform%20Resource%20Locator.png?raw=true)

---

## HTTP Messages
  packets of data exchanged between a user (the client) and the web server.
- **There are two types of HTTP messages**
- HTTP Requests: Sent by the user to trigger actions on the web application.
- HTTP Responses: Sent by the server in response to the user’s request.

![HTTP](https://github.com/user-attachments/assets/66a4068e-79a3-4909-9f22-bf9a9bc65b76)

- **Start Line** It tells you what kind of message is being sent—whether it's a request from the user or a response from the server.
- **Headers** made up of key-value pairs provide information sent with HTTP requests and responses.
- **Empty Line** divider that separates the header from the body it’s essential because it shows where the headers stop.
- **Body** actual data is stored.
  - **request** the body include data the user wants to send to the server (form data).
  - **response** it’s where the server puts the content that the user requested (webpage , API data).

![HTTP Messages](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/HTTP%20Messages.png?raw=true)


