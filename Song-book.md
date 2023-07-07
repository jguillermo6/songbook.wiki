# Summary

The purpose of this project is to create a PWA which allows the users to save their songs with their chords, move the harmony of any song on intervals of 1/2, and share those songs with other users

## Data Base
The following entity relationship diagram pretends to show the MVP (minimum viable product) of the DB.

In general, the purpose of the DB is to store the users, their songs as plain strings and has a record of the shared songs between users.

```mermaid
erDiagram 
    User ||--|{ Song : has
    User ||--|{ Shared : has
    User {
        GUID Id
        string Name        
    }
    Song {
        GUID Id
        string Content
    }
    Shared {
        GUID SongOwner PK "user id user id owner of the song"
        GUID ReceivingUser PK "user who receives the song"
        GUID SongId "it doesn't have a relation with the song table, log is the only purpose"
    }
```

## Components Mockup

![](https://drive.google.com/file/d/1sB-lX2X_Kzz9A-qmStwVJnHO_MiMbuLX/view?usp=sharing)
