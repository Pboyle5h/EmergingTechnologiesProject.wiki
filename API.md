####List of API calls that can be made to the server:
API URL | HTTP Method | Request Data | Response Data 
------------ | ----------- | ----------- | -----------
"/" | GET | None. | index.html and all required resources. This includes the whole angular 2 app.
"/api/savePost" | POST | Post Object and Session Cookie Object. | ThreadPost object that includes all posts.
"/api/getThreadPosts" | POST | Object with ThreadPost ID and Session Cookie. | ThreadPost object that includes all posts.
"/api/saveThread" | POST | Thread object and Session Cookie. | The thread object that was saved.
"/api/getThreads" | POST | Session Cookie object. | Array of all threads.
"/api/createUser" | POST | Object with username and password. | None.
"/api/login" | POST | Object with username and password. | Session Cookie object.
"/api/logout" | POST | Session Cookie object. | None.