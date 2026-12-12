Tags: [[__Backend_Engineering]]
#BackendEngineering 

# Introduction
We can group HTTP servers into 2 categories:
# Servers that deliver frontend files
Servers that deliver frontend files to a browser, for example:
- Nginx
- Apache
- CDN services
- Vite (during development)

They send files like HTML, CSS, JavaScript (that runs in a browser).
# Servers that execute application logic
Their primary responsibility is to execute backend code and return results. They interact with a database.

Usually JavaScript code running in a browser makes a HTTP request to such a backend server and it only sends back data that is used to update frontend.

Examples:
- Spring Boot    
- Node.js (Express, NestJS)
- Python (Django, FastAPI)
- ASP.NET Core

They typically:
1. Receive an HTTP request.
2. Execute application logic.
3. Possibly communicate with databases or other services.
4. Return data, often JSON.