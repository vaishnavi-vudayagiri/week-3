### Steps to create backend with DB

1. Generate pacakage.json

2. Create express server

3. Install mongoose and connect  to MongoDB server
        
        REST API ----- MongoDB native driver -----> DB Server
        REST API ----- Mongoose ODM Tool     -----> DB Server -----

4. Build USER REST API
        -Create User
        -Read all users
        -Read a user by ID
        -Update a user by ID
        -Delete a user by ID

5. Create Schema and Model of the Resource(User) 

6. Create User API and define routes




----> Handling unavailable resources
----> Validators during update
----> Hashing password  //it is irreversable (no rehashing)  (bcryptjs)
----> Unique fields 
----> Refined version of error handling middleware




### User Authentication (Login)
    -Submit Token And Get Token

    req ------> Public Routes (By anyone)
    req ------> middleware ------> Protected Routes (By authenticated users only)