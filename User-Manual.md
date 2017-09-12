
## Launch and connect

Launch, cf. [[Installation]]  
Look for the server port of the Backend.  
And put that number in the top field of the client.
Sign-up.  
Sign-in.   

## Single-user usage

Create items.  
List them.  
Look at their details.  
Edit them.   
Search for them.  
Visit your account.   
Logout.  
Sign-in.    

## Multi-server single-machine usage

Launch two clients.
Launch two Backends on two different ports. 
Make sure that they know each other, or at least a common RendezVous server.
All this is in the Application.java file

    jxtaPort=...                         //put this backend's port
    rdvPeerIds={tcp://....,tcp://...}    //known peers to start with

Sign each client to a different backend.
Create items.  
Search for each others items.
Edit them.   
Search for each others items.

Remark: it is OK if only the second backend to be launched, knows the one that is already launched.

## Multi-machine usage (XXXXXXXXXXXXXXX)

Create a wifi hotspot with some smartphone for instance; so that you are sure to be on the same local network.  
Create items.  
Search for them.  
Create items.  