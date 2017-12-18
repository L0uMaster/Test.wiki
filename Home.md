# CONNECTION
### To connect to the backend use:

```js
  let socket = io.connect("YOUR_IP:2002");
  socket.on("rauth", function() {  //backend answer from connection
      if (getCookie("hash") != "") { //Get Cookie hash
        socket.emit("auth", {        //************
            hash: getCookie("hash")  // emit login with user
        });                          //************        
      } else {
        socket.emit("anonymous"); // emit anonymous login (when user didn't connected to steam yet)
      }
  });
```

### As a answer to the rauth the backend will send "loadpage":
### loadpage:
  * signed: true/false
  * user: OPTIONAL This will only be returned if the hash was found
    * username: Steam profile name, as string
    * balance: User balance (this variable won't be updated), as float
    * tradeurl: Steam Trade URL of the user, as string
    * profilepic: Steam profile picture of the user, as string
    * steamid: user steamid, as string
    * depositamount: Deposited total, as float
    * gamesplayed: number of games the user played, as float
    * coinflipwon: number of games the user won, as float


### To send feedback the backend will always use two events "showerror" and "showsuccess" to handle this you should use like this

```js 
socket.on("showerror", function(data) {
    //data.error - this will be the error
});

socket.on("showsuccess", function(data) {
    //data.msg - this will be the message
});
```



# CHAT

 ### chat: to send new message (user must be signed)
  - message: The desired message as String.
  
 ### newchat: to recieve the new message, this will be send to all the connected sockets
  - name: Username as string
  - photo: profile picture link as string
  - message: Message as string
  
 ### chathistory: request chat history
  - rchathistory: response to "chathistory"
    - chat: A array containing all the newchats objects
  
  
# RANDOM

### online(online)
  - online: current online players, as int

this will be send everytime someone connects

Example:

```js
  socket.on("online", function(data) {
     //data.online
  });
```


  
# UTILS

## GET ACCOUNT DETAILS
### socket.emit("account");

this will return raccount

### socket.on("raccount");
  * user: user object

Example:

```js
  socket.emit("account"); //request raccount
  socket.on("raccount", function(data) {
     //data.user
  });
```

## RELOAD INVENTORY
### socket.emit("reloadinv");

this will return rreloadinv

### socket.on("rreloadinv");
    * inv: An array of the user's inventory items, as EconItem objects (node-steam-tradeoffer-manager)

```js
  socket.emit("reloadinv"); //request reloadinv
  socket.on("rreloadinv", function(data) {
     //data.inv
  });
```

## SAVE TRADE URL
### socket.emit("reloadinv");
  - turl: TradeUrl as string

This is used to save the Trade URL

```js
  socket.emit("saveturl", {
    turl: "https://steamcommunity.com/tradeoffer/new/?partner=440029355&token=QBinOkOq"
  });
```

  
CREATE A NEW BET
- ccbet: this is the bet event the most import part
  Join must contain:
    - gameid: gameid as int
  Create must contain:
    - betamount: bet amount balance, as float
	- side: Coinflip side t/ct, as string
	
NEW COINFLIP CREATED EVENT
- newgameCF
  - new:
    - gameID: ID of the current flip, as int
	- steamID1: SteamID of the creator of the flip, as string
    - steamID2: OPTIONAL SteamID of the joiner of the flip, as string
    - totalPrice: Total flip price, as float
    - joinable: If the flip is joinable, as boolean
    - hash: sha256 of the secret + percent
    - percent: OPTIONAL Winning percent of the flip (only showing when joinable = false), as float
    - secret: OPTIONAL Secret to complement hash (only showing when joinable = false), as string
    - side: Creator side ct/t, as string
    - photo1: Creator Profile Picture, as string
    - name1: Creator Username, as string
    - photo2: OPTIONAL Joiner Profile Picture, as string
    - name2: OPTIONAL Joiner Username, as string
  - created: Reason of the update Created or Joined, as boolean



