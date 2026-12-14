```mermaid
    sequenceDiagram
    participant browser
    participant server

    Note left of browser : The browser browser uodate the page with the new note before sending it to the server

    browser->>server : POST The new note with a JSON format ({"content":"test","date":"2026-12-14T20:52:34.407Z"}) 
```
