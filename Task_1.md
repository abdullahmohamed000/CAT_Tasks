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

![Web Application Overview](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Web%20Application%20Overview.png?raw=true)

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

![Uniform Resource Locator](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Uniform%20Resource%20Locator.png?raw=true)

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

![HTTP Messages](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/HTTP%20Messages.png?raw=true)

---
## HTTP Request: Request Line and Methods
  what a user sends to a web server to interact with a web application.

![HTTP Messages](https://github.com/user-attachments/assets/9799b80e-b865-4e39-9005-11a63fdcf966)

- **Request Line** first part of HTTP request.
  - It has three main parts (HTTP method , URL path, HTTP version)
  -  **HTTP Methods** tells the server what action the user wants to perform.
    -  **GET** Used to **fetch** data from the server without making any changes (show plaintext)
    -  **POST** **Sends** data to the server. used to Create or Update. **Reminder** Always validate and clean the input to avoid attacks (SQL injection , XSS).
    -  **PUT** Replaces or updates something on the server. **Reminder** Make sure the user is authorised to make changes before accepting the request.
    -  **DELETE** Removes something from the server. **Reminder** Make sure only authorised users can delete resources.
    -  **Few others used in specific cases**
      - **PATCH** Updates part of a resource (small changes).
      - **HEAD** Works like GET but only retrieves headers.
      - **OPTIONS** Tells you what methods are available for a specific resource.
      - **TRACE**  It shows which methods are allowed often for debugging. Many servers disable it for security reasons.
      - **CONNECT** Used to create a secure connection.

- **URL Path** Tells the server where to find the resource the user is asking for.

- **HTTP Version**
  shows the protocol version.
  - **HTTP/0.9** The first version only supported GET requests.
  - **HTTP/1.0** Added headers and better support for different types of content, improving caching.
  - **HTTP/1.1** Brought persistent connections chunked transfer encoding and better caching. It’s still widely used today.
  - **HTTP/2** Multiplexing, header compression, and prioritisation for faster performance.
  - **HTTP/3** uses a new protocol (QUIC) for quicker and more secure connections.

![HTTP Method](https://github.com/user-attachments/assets/9ba308cc-7fe1-44a8-aff9-5af5235acd45)

---
## HTTP Request: Headers and Body
# Request Headers 
  allow extra information to be conveyed to the web server about the request.
- **Common Request Headers**
  - **Host** ( Host: tryhackme.com ) name of the web server the request.
  - **User-Agent** ( User-Agent: Mozilla/5.0 ) information about the web browser the request is coming from.
  - **Referer** (Referer: https://www.google.com/) URL from which the request came from.
  - **Cookie** (Cookie: user_type=student; room=introtowebapplication; room_status=in_progress) Information the web server previously asked the web browser to store is held in cookies.
  - Content-Type (Content-Type: application/json) format of data is in the request.

# Request Body
  - **URL Encoded (application/x-www-form-urlencoded)**
     Format data is structured in pairs of key and value ( key=value) Multiple pairs separated by (&) ( key1=value1&key2=value2 ).
  - **Form Data (multipart/form-data)**
      Allows multiple data blocks to be sent where each block is separated by a boundary string. used to send binary data ( uploading files , images )
  - **JSON (application/json)**
      data can be sent using the JSON (JavaScript Object Notation) structure. Data is formatted in pairs of name : value. Multiple pairs are separated by commas, all contained within curly braces { }.
  - **XML (application/xml)**
       data is structured inside labels called tags, which have an opening and closing.

![Headers Task](https://github.com/user-attachments/assets/79293779-7dcd-4cfb-89a0-d21524385b0d)

---
## Status Line and Status Codes
# Status Line
   First line in every HTTP response. It gives you three key pieces of info:
     1. **HTTP Version**: Version of HTTP is being used.
     2. **Status Code**: Three-digit number showing the outcome of your request.
     3. **Reason Phrase**: Short message explaining the status code.

# Status Codes and Reason Phrases
The **Status Code** is the number that tells you if the request succeeded or failed, while the **Reason Phrase** explains what happened. These codes fall into five main categories:
1. **Informational Responses (100-199)**: Server has received part of the request and is waiting for the rest. It’s a "keep going" signal.
2. **Successful Responses (200-299)**: The server processed the request and sent back the requested data.
3. **Redirection Messages (300-399)**: Resource you requested has moved to a different location, usually providing the new URL.
4. **Client Error Responses (400-499)**: Problem with the request. Maybe the URL is wrong, or you’re missing some required info, like authentication.
5. **Server Error Responses (500-599)**: Server encountered an error while trying to fulfil the request. These are usually server-side issues and not the client’s fault.

**Common Status Codes**
- 100 (Continue): The server got the first part of the request and is ready for the rest.
- 200 (OK): The request was successful, and the server is sending back the requested resource.
- 301 (Moved Permanently): The resource you’re requesting has been permanently moved to a new URL.
- 404 (Not Found): The server couldn’t find the resource at the given URL.
- 500 (Internal Server Error): Something went wrong on the server’s end, and it couldn’t process your request.

![Status Line and Status Codes Task](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Status%20Line%20and%20Status%20Codes.png?raw=true)

---
## HTTP Response: Headers and Body
# Required Response Headers
![Required Response Headers](https://github.com/user-attachments/assets/32cfdab6-d51a-4bab-afa7-902d6a4a23ef)

- Date: Shows the exact date and time when the response was generated by the server.
- Content-Type: kind of content it’s getting, like whether it’s HTML, JSON, or something else. It also includes the character set (like UTF-8) to help the browser display it properly.
- Server: Shows what kind of server software is handling the request. It’s good for debugging, but it can also reveal server information that might be useful for attackers, so many people remove or obscure this one.
- Set-Cookie: This one sends cookies from the server to the client, which the client then stores and sends back with future requests. To keep things secure, make sure cookies are set with the **HttpOnly** flag (so they can’t be accessed by JavaScript) and the **Secure** flag (so they’re only sent over HTTPS).
- Cache-Control: This header tells the client how long it can cache the response before checking with the server again. It can also prevent sensitive info from being cached if needed (using no-cache).
- Location: This one’s used in redirection (3xx) responses. It tells the client where to go next if the resource has moved.

# Response Body
  Is where the actual data lives—things like HTML, JSON, images, etc., that the server sends back to the client.

![Response Headers and Body](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Response%20Headers%20and%20Body.png?raw=true)

---
## Security Headers
HTTP Security Headers help improve the overall security of the web application by providing mitigations against attacks like Cross-Site Scripting (XSS), clickjacking.

# Content-Security-Policy (CSP)
CSP header is an additional security layer that can help mitigate against common attacks like Cross-Site Scripting (XSS).
Example CSP header:

` Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.tryhackme.com; style-src 'self' `

- **default-src**: default policy of self, which means only the current website.

- **script-src** policy for where scripts can be loaded from, which is self along with scripts hosted on `https://cdn.tryhackme.com `

- **style-src** policy for where style CSS style sheets can be loaded from the current website (self).

# Strict-Transport-Security (HSTS)
HSTS header ensures that web browsers will always connect over HTTPS.
Example of HSTS:

 `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`

 - **max-age**: Expiry time in seconds for this setting.

 - **includeSubDomains**: optional setting that instructs the browser to also apply this setting to all subdomains.

 - **preload**: optional setting allows the website to be included in preload lists. Browsers can use preload lists to enforce HSTS before even having their first visit to a website.

# X-Content-Type-Options
X-Content-Type-Options header can be used to instruct browsers not to guess the MIME type of a resource but only use the Content-Type header.
Example:

`X-Content-Type-Options: nosniff`

- **nosniff**: Directive instructs the browser not to sniff or guess the MIME type.

# Referrer-Policy
This header controls the amount of information sent to the destination web server when a user is redirected from the source web server.
Examples of Referrer-Policy:

- `Referrer-Policy: no-referrer`
- `Referrer-Policy: same-origin`
- `Referrer-Policy: strict-origin`
- `Referrer-Policy: strict-origin-when-cross-origin`

- **no-referrer**: completely disables any information being sent about the referrer.

- **same-origin**: policy will only send referrer information when the destination is part of the same origin.

- **strict-origin**: policy only sends the referrer as the origin when the protocol stays the same.

- **strict-origin-when-cross-origin**: similar to strict-origin except for same-origin requests, where it sends the full URL path in the origin header.

![Security Headers](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Security%20Headers.png?raw=true)

---
## Practical Task: Making HTTP Requests

![Flag](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/HTTP%20Flag1.png?raw=true)

![Flag](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/flag%20http.png?raw=true)

![Flag](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Flag2http.png?raw=true)

![Flag](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/flag2.png?raw=true)

![Flag](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Flag3http.png?raw=true)

![Flag](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Flag%203.png?raw=true)

![Flag](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Complete%20task1.png?raw=true)
