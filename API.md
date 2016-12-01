####Table of Calls being made to the server:
API URL | HTTP Method | Request Data | Response Data 
------------ | ----------- | ----------- | -----------
"/" | GET | Request index.html. | index.html and all required resources.
"/blogs" | POST | Get Blog post | All blogs.
"/blogs" | GET | Get Specific blog post | get specific blog.
"/register" | POST | Store Inputted Data to the databas | status code 200 if ok otherwise error code
"/login" | POST | Compares the data entered with data in the database| status code 200 if ok otherwise error code
"/logout" | POST | reset all data required for use of website to nil| status code 200 if ok otherwise error code
"/user" | POST | Send new post data to database | A new blog post with all data required
"/user" | PUT | Not Implemented | Not Implemented 
"/user" | DELETE | Deletes session cookies realted to user and deletes post| returns status code 200 if ok otherwise error code
"/user" | GET | Gets the user specific blogs from datatbse | user specific blog returned



