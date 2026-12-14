```mermaid
    sequenceDiagram
        participant browser
        participant server
    
        browser->>server : POST https://studies.cs.helsinki.fi/exampleapp/new_note
        activate server
        Note right of server : The server stores the new note
        server-->>browser : HTTP 302
    
        Note right of browser : The code 302 ask the browser to perform a get requests on the page defined by "Location", here it's the "/notes" adress
        deactivate server
    
        browser->>server : GET https://studies.cs.helsinki.fi/exampleapp/notes
        activate server
        server-->>browser : HTML code
        deactivate server
    
        browser->>server : GET https://studies.cs.helsinki.fi/exampleapp/main.css
        activate server
        server-->>browser : main.css
        deactivate server
    
        browser->>server : GET https://studies.cs.helsinki.fi/exampleapp/main.js
        activate server
        server-->>browser : main.js
        deactivate server
    
        Note right of browser : The browser starts to execute the JavaScript instructions
    
        browser->>server : GET https://studies.cs.helsinki.fi/exampleapp/data.json
        activate server
        server-->>browser : [{"content":"HTML is easy","date":"2019-05-23T17:30:31.098Z"},{"content":"Browser ...}]
        deactivate server
    
        Note right of browser : The browser executes the event handler to display notes
```
