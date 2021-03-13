``` javascript 
{
  entities: {
      users: {
             1: {
                id: 1,
                username: "chrissy",
                email: "chrissy@gmail.com",
                img_url: "https://media- 
                exp1.licdn.com/dms/image/C4D03AQHXNfVJJhpGfA/profile- 
                displayphoto-shrink_800_800/0/1611191235623? 
     e=1620864000&v=beta&t=pEjiLY0DeY2xSNBZszpBoHgjwVFTS5ULvwr3bp5_FAQ"
               }
            2: {
               id: 2,
               username: "shanto",
               email: "shanto@gmail.com",
               img_url: "squirtle.com/image/squirtle.jpg"

               }

         }

     songs: {
            1: { id: 1,
                 artist_id: 2,
                 title: "Singing in the rain",
                 genre: "Pop-punk",
                 description: "Just singin'",
                 img_url: "squirtle.com/image/squirtle_sings.jpg",
                 created_at: 4/20/2008 8:30:52 AM
               }
            2: { id: 2,
                 artist_id: 2,
                 title: "Mikasa Sucasa",
                 genre: "Classical",
                 description: "A wonderful ode to the most powerful 
                               soldier",
                 img_url: "aot.com/image/mikasa.jpg",
                 created_at: 8/4/2019 8:13:24 PM
                }
            3: { id: 3,
                 artist_id: 1,
                 title: "Brown Bear",
                 genre: "Ballad",
                 description: "For the cutest bear in the world",
                 img_url: "bears.com/images/brownbear.jpg",
                 created_at: 1/1/2000 3:30:52 AM
                }
            }
      
       comments: {
                 1: { id: 1,
                      body: "wow, this is so good! like seriously, this 
                             slaps so hard",
                      author_id: 1,
                      song_id: 1,
                    }
                 2: {id: 2,
                      body: "yoooooooo i cant believe this",
                      author_id: 2,
                      song_id: 3,
                    }
                 3: {id: 3,
                      body: "meh, its okay",
                      author_id: 1,
                      song_id: 2,
                    }

                 }

  }

  ui: {
       modal: false,
   }



  session: {
       current_userId: 2,
       songPlaying: true,
       currentSongId: 6,
       nextSongId: 7,
     }



  errors: {
      login: ["Invalid username or password"],
      songs: ["Song title cannot be blank"],
      comments: ["Comment cannot be blank"],
   }


}
```