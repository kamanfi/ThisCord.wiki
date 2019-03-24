      Our components are organized as follows:

      Root
       App
        NavBar1: will be always on the left side of the screen it will hold icons that will correspond to 
            **`__`**     servers user has joined.
        NavBar2: will hold channels of server users has joined, it will be displayed next to navbar1, it will 
                 change based on input from navbar1.
        ChatComponent(Main component): it will be broken i
 
      Footer
     The following routes, defined in App, will render components between NavBar and Footer.

/
Splash
/login
SessionForm
/signup
SessionForm
/feed
ChirpIndex
ChirpIndexItem
/users/:userId
ProfileComponent
ChirpIndex
ChirpIndexItem
/chirps/new
ChirpForm
/chirps/:chirpId
ChirpShow
/chirps/:chirpId/edit
ChirpForm