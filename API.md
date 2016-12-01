####Table of Calls being made to the server:
API URL | HTTP Method | Request Data | Response Data 
------------ | ----------- | ----------- | -----------
"/" | GET | None. | index.html and all required resources.
"/blogs" | POST | Post Object and Session Cookie Object. | ThreadPost object that includes all posts.
2/users" | POST | Object with ThreadPost ID and Session Cookie. | ThreadPost object that includes all posts.
