
    {

    entities: {

    Users: {
      1: {
        id: 1,
        username:  "Kwasi Amanfi",
        discord_id: "Kwasi Amanfi#42"
        email: "kamanfi@gmail.com"
        img_url: "mydisk/kwasi/amanfi.jpg"
        servers:[11,25]
      },
      2: {
        id: 2,
        username:  "Jack Sparrow",
        discord_id: "Jack Sparrow#18"
        email: "captainjack@#1pirate.com"
        img_url: "mydisk/jack/sparrow.jpg"
        servers:[11,25]
      },
      3: {
        id: 3,
        username:  "kwasi Amanfi",
        discord_id: "Kwasi Amanfi#1"
        email: "theRealKwasi@killthefake.com"
        img_url: "mydisk/kwasi/realamanfi.jpg"
        servers:[11,25]
      }
    },

    Servers: {
      11: {
        id: 11,
        server_name: "Oder of the Lamb",
        moderator_id: 1,
        img_url: "mydisk/goat/pretendingtobealamb.jpg",
        Text_Channels:[1]
        Users: [1,2,3]
      },
      25: {
        id: 25,
        server_name: "Oder of the goat",
        moderator_id: 2,
        img_url: "mydisk/lamb/goatundercover.jpg"
        Text_Channels[2,3]
        Users: [1,2,3]
      }
    }

    Text Channels: {
      1: {
        id: 1,
        server_id:  11,
        channel_name: "WoolCareTips"
        msgs: [1,2]
      },
      2: {
        id: 2,
        server_id:  25,
        channel_name: "GoatTalk23"
      },
      3: {
        id: 3,
        server_id:  25,
        channel_name: "GoatTalk1"
        msgs: [3]
      }
    },
    
    },
    
    Messages: {
      1: {
        id: 1,
        channel_id:  1,
        channel_type: "text",
        author_id: 1,
        body: "BAH BAH BLACK SHEEP"
        created_at: 4/4/2019, 12:00 pm	
      },
      2: {
        id: 2,
        channel_id:  1,
        channel_type: "text",
        author_id: 1,
        body: "HAVE YOU ANY WOOL?"
        created_at: 4/4/2019, 12:01 pm     
       },
      3: {
        channel_id:  3,
        channel_type: "text",
        author_id: 2,
        body: "WHO LIVES IN A PINEAPPLE UNDER THE SEA"
        created_at: 4/4/2019, 12:11 pm     
      }
    },
    
    },

***


    ui: {

    loading: true/false
    modal: login_modal
    },

    errors: {

    login: ["Incorrect username/password combination"],
    messageForm: ["Message body cannot be blank"],
    },

    session: { currentUserId: 1 }
    }