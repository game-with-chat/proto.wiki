# parts of game
account - loggedin account
    connections - methods of loging in discord, github, google
    rank - owner, admin, mod, player
    players - includes bots
        type - basic,bot,child
        inventory
        gear
        room - last room
game - active game session
room - rooms you can talk in
    chat - talking
    players - player in the room
        accountid

    triggers - doors and minigames

# socket.io ( game specific)
## client to server messages
* connection
* auth
* movement
* chat message
* disconnect

* debug - send debug request


## server to client
* room update
* chat
* player join
* player leave
* inventory

# rest api
authentification flow

room info - player list
player info

# rss
room list
item list