Tags: [[__Full_Stack_Engineering]]
#FullStackEngineering 

# Introduction
The Network tab in browser DevTools lets you inspect network communication between the browser and external servers. Inspecting HTTP requests and responses is one of its main purposes.
## 1. Inspecting HTTP requests and responses

This is probably the most common use.

When a website loads data from a backend, you can inspect:

- **Request URL** – which endpoint was called.
- **Request method** – GET, POST, PUT, DELETE, etc.
- **Request headers** – authorization tokens, cookies, content type, etc.
- **Request payload** – data sent to the backend.
- **Response status** – 200, 400, 401, 403, 500, etc.
- **Response headers** – metadata returned by the server.
- **Response body** – JSON, HTML, or other returned data.
## 2. Debugging failed requests

You can quickly identify problems such as:

- 401 Unauthorized – authentication problem.
- 403 Forbidden – authorization problem.
- 404 Not Found – incorrect endpoint.
- 500 Internal Server Error – backend error.
- CORS errors – browser security restrictions.
- Incorrect request payload – frontend sends unexpected data.

For example, if your Spring Boot backend returns 403, you can inspect the request and check whether the frontend actually sent the expected authorization header.

## 3. Inspecting website performance

The Network tab also helps you understand how quickly a website loads.

You can inspect:

- How long individual requests take.
    
- How much data is transferred.
    
- Which requests take the longest.
    
- Whether requests are executed sequentially or concurrently.
    
- Whether responses are served from browser cache.
    
- Whether resources are downloaded multiple times unnecessarily.
    

For example, you might discover that a website makes 30 API requests when loading a single page, potentially explaining why it loads slowly.
## **4. Inspecting different types of network communication**

It's not limited to HTTP REST APIs.

You can also inspect:

|Type|Purpose|
|---|---|
|Fetch / XHR|API requests, usually REST|
|WebSocket|Persistent, bidirectional communication|
|EventStream|Server-Sent Events (SSE)|
|JS|JavaScript files downloaded by the browser|
|CSS|Stylesheets|
|Img|Images|
|Media|Audio and video|
|Font|Downloaded fonts|
|Doc|HTML documents|

For example, if an application uses WebSockets for real-time notifications, you can inspect the connection and messages exchanged through it.

## **5. Understanding browser caching**

You can investigate whether the browser:

- Downloads a resource from the server.
    
- Retrieves it from memory cache.
    
- Retrieves it from disk cache.
    
- Revalidates a cached resource using ETag or Last-Modified.
    

This is useful when debugging caching problems.