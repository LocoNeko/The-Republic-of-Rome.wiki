The goal is for the server to push a notification that refreshes the displays on all relevant clients.

It needs a _server-side_ program that always runs in the background, opening the sockets for pushing notifications.

It also needs some _client-side_ code to emit and receive these notifications.

The server code is written in node.js :

`var io = require('socket.io')(8080);  `  
  
`io.on('connection', function(socket){  `  
    `socket.on('Update', function(gameId){  `  
        `setTimeout(function () {  `  
            `socket.broadcast.emit('Update' , gameId);  `  
            `console.log('Update from Game : ', gameId);  `  
        `}, 250);  `  
    `});  `  
`});  `  

What this does is to open a socket on port 8080 and upon receiving an 'Update' event, broadcast it to all other connected clients. The only parameter for the broadcast is a **gameId**.