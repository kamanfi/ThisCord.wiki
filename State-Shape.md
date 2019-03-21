
{
  entities: {
    Users: {
      1: {
        id: 1,
        username:  "Kwasi Amanfi",
        discord_id: "Kwasi Amanfi#42"
        email: "kamanfi@gmail.com"
        img_url: "mydisk/kwasi/amanfi.jpg"
      },
      2: {
        id: 2,
        username:  "Jack Sparrow",
        discord_id: "Jack Sparrow#18"
        email: "captainjack@#1pirate.com"
        img_url: "mydisk/jack/sparrow.jpg"
      },
      3: {
        id: 3,
        username:  "kwasi Amanfi",
        discord_id: "Kwasi Amanfi#1"
        email: "theRealKwasi@killthefake.com"
        img_url: "mydisk/kwasi/realamanfi.jpg"
      }
    },

    Servers: {
      11: {
        id: 11,
        server_name: "Oder of the Lamb",
        moderator_id: 1,
        img_url: "mydisk/goat/pretendingtobealamb.jpg",
        
      },
      25: {
        id: 25,
        server_name: "Oder of the goat",
        moderator_id: 2,
        img_url: "mydisk/lamb/goatundercover.jpg"
      }
    }
  },

  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}