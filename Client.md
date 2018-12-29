# The Client
## Overview
The client program is the program the user will be interacting with and is the only one able to directly receive user commands. 
The main functionality of the client is to receive, interpret and send messages from and to the server. 
Before the main function of the program, is a small handful of custom functions, their purpose is to send and receive messages for the client and help not cluttering the main function itself. 

### mainMenu
'mainMenu' is a list of instructions and help to the user. It is called at the beginning of the program and serve as a greeting to help the user get started. 

### receiveMsg
'receiveMsg' (receive message) is the function which will receive messages from the server. It will first listen for a message from the socket the server connects to and when a message is received it will "translate" it and then output it to the user. 
The function will also check for more than one incoming message from the server. It does this by listening for '\n' at the beginning of the received message. This is written in an 'if'-statement in the 'do while'-loop within the function. 

### sendMsg
'sendMsg' (send message) will receive the users input commands as a string, convert it to a char array and then send it to the server. 

## The main function
The main function firsts runs the mainMenu before starting a while-loop which is where the program itself runs. 
The first thing that happens in this loop is that the socket is set up and a connection is made to the server through an address and a socket port. 
The function will then run both the receiver and sender functions for messages before checking for the word 'quit' in the sent message. If the word 'quit' matches, the program will shut down. 