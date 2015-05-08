The goal is for the server to push a notification that refreshes the displays on all relevant clients.

It needs a _server-side_ program that always runs in the background, opening the sockets for pushing notifications.

It also needs some _client-side_ code to emit and receive these notifications.

## Server side

The server code is written in node.js :

    var io = require('socket.io')(8080);    
      
    io.on('connection', function(socket){    
        socket.on('Update', function(gameId){    
            setTimeout(function () {    
                socket.broadcast.emit('Update' , gameId);    
                console.log('Update from Game : ', gameId);    
            }, 250);    
        });    
    });    

What this does is to open a socket on port 8080 and upon receiving an 'Update' event, broadcast it to all other connected clients. The only parameter for the broadcast is a **gameId**.

## Client side

On the client side, the socket.io server is connected to a URL given as an attribute ("ws_client") to the HTML tag, so it can be passed as part of a config file.

The **Update** event triggers a reloading of the window if the **realms** are the same. The realm is a gameId or "Lobby".

    var socket = io.connect($("html").attr('ws_client'));   
        socket.on('Update', function(realm){   
            if ( realm === $("title").attr('realm') ) {   
                window.location.reload(true) ;   
        }   
    });     

Finally, the update event is called every time content is submitted through a form, or through any other action that could potentially change the game's state (_e.g. dragging and dropping a card_). Calling the update is done through "**emit**" 

    socket.emit( 'Update', gameId );   
