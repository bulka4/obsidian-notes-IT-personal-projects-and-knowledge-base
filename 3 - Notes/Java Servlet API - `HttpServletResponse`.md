Tags: [[_Java]] [[__Programming_languages]] [[_Java_Servlet]]
#Java #ProgrammingLanguages #JavaServlet 

# Introduction
Represents the HTTP response that your application sends back to the client.

It's useful whenever you need direct control over the HTTP response.

**Common applications:**
- **Authentication:** returning `401 Unauthorized`.    
- **Authorization:** returning `403 Forbidden`.    
- **File downloads:** setting content type and content disposition.    
- **Cookies:** adding or modifying cookies.    
- **CORS:** setting appropriate response headers.    
- **Caching:** setting cache-control headers.    
- **Custom responses:** writing response content directly.    

Example outside Spring Security:
```java
@GetMapping("/download")
public void download(HttpServletResponse response) throws IOException {

    response.setContentType("text/plain");
    response.setHeader(
        "Content-Disposition",
        "attachment; filename=\"example.txt\""
    );

    response.getWriter().write("Example file content");
}
```

This sends a file download response to the client.