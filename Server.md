# The Server
## Overview
The server is where all the main computing is handled for the program. It have similar functions to the client in being able to receive, translate and display messages to and from the client, but it also manages the game itself. This is primarily done through the class 'GameManager' (usually referred to as 'GM' within the code). The 'GameManager'-class uses elements from the other classes to construct and run most of the game. This is done to lessen the clutter and length of the main function of the server. 

### GameManager
'GameManager' is the class where most of the game itself is handled. It has access to the variables and functions of the 'Hero' and 'CPU' classes through its header. These two classes in turn connects to the 'Enums' and 'Unit' classes. 
'GameManager' contains getters and setters for the players characters in the beginning. The class also contains a list of functions for the game, like being able to determine which attacks both players have used based on input commands and a list of enums, determining which attack is stronger, resolving combat,  determining a winner and fetching display messages for a variety of these functions. 

### Enums
The 'Enums' class is not a "real" class per say, but instead a central place for enums to be stored. The enums within the header is used for navigating the menu - "menuNav" - and when the players pick attacks - "AttackType". Both of these serve as keywords for the program to use in various switches. 

### Unit, Hero and CPU
'Unit' is the superclass to both 'Hero'. 'Unit' contains the essential data for both players, such as their base stats and their variable type as well as getters and setters for these. It contains no functions, as those are defined within 'Hero' and 'CPU' instead. 
'Hero' contains functions for determining which attack is chosen as well as applying and calculating damage. 
'CPU' is a subclass to 'Hero' as many of the same functions are needed, but since it is not run by a person, it needs its own functions to work as a player instead. 

## The main function
The main function itself contains a few global variables for setting up the sockets and for message-handling as well as some custom functions. These functions handle messages to and from the client. There is also a function for converting all inputs to lower case, making the program not case sensitive. Navigating the game through "menus" is also done here. 
The main function will first set up the connection through a socket port and an address before awaiting an input from the user. It will use this input to navigate the switch controlling the main menu. 
When versus mode is entered, the program will start a loop for running this part of the program before again listening for a new input from the user. This input is then used for the combat.
The rest of the program is a lot of displayed messages fetched from 'GameManager' which runs in order. 