
    Backend Routes
    HTML
    GET / StaticPagesController#root



***


    API Endpoints


***

    users
    GET /api/users - returns the user information of all users.
    POST /api/users - sign up
    session
    POST /api/session - log in
    DELETE /api/session - log out

***

    Server 
    GET /api/servers - returns all servers (filtered by servers user has joined)
    GET /api/servers/:id - returns server
    POST /api/servers - creates server
    PATCH /api/servers/:id - edit a server
    DELETE /api/servers/:id - deletes a server (only if user is a mod)


***

   Text Channels
   
    GET /api/text_channels - returns all channel (filtered by channels that belong to server using a selector?).
    GET /api/text_channels/:id - returns relevant information about text channel.(users in channel?)
    POST /api/text_channels - creates channel (only if user is a mod)
    PATCH /api/text_channels/:id - edit a channels name (only if user is a mod)
    DELETE /api/text_channels/:id - deletes a channel (only if user is a mod)

   Text Channels
   
    GET /api/messages- returns all messages (filtered by server that message belongs to, using a selector).
    GET /api/messages/:id - returns relevant information about message (eg, author of message)
    POST /api/messages - creates messag