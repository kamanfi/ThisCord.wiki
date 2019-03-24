      Our components are organized as follows:

      Root
       App
        NavBar1: will be always on the left side of the screen it will hold icons that will correspond to 
                 servers user has joined.
        NavBar2(Server list component): will hold channels of server users has joined, it will be displayed next 
                                        to navBar1, it will change based on input from navBar1.
         ChatComponent(Main component): has a text input where  user can type messages and a textArea that will
                                        display messages that that are from all users in the server. It will be 
                                        displayed once a user has joined a server.
       
         StatusDisplay: Will only be displayed once a user joins a server, it will show online status of users 
                        who have joined server.


