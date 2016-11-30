Welcome to the strings-against-medialogy-server wiki!

For this mini project we have recreated the game "Cards Against Humanity" and called it "Strings Against Medialogy".
In this game you need to be three or more players, of whom one will be the judge. The players take turns at being the judge, so that for each round in the game, a new player is the judge. When the game begins each player gets five "answer cards", and one "question card" is presented on which there is a blank phrase. Every player then picks one of their "answer cards" to fill in the blank phrase on the "question card". The role of the judge is then to pick the "answer card" that filled in the blank phrase in the funniest way, and the player who submitted this card gets a point. The judge is of course not able to submit an "answer card". Then a new round begins, a new player becomes the judge, and the players will receive a new "answer card", so that all players have five "answer cards" at all time.    

For the server and client to communicate in this game, we used the TCP protocol, which is a complex, connection oriented, reliable and adaptive protocol. The TCP is used to ensure that all data sent over the network is received in the correct order and that nothing is missing. If anything is lost or corrupted the TCP will make sure that it is sent again.The TCP protocol can however be quite slow in comparison to other protocols since it has to handle all of these things. By using TCP the connection between the client and server is open during the whole game.    

We had some problems with tracking contributions on Github, so on Github it looks like some of us has done a lot while others have done nothing. We did however all contribute to this mini project by doing a part of the code each, and a list of all the tasks and who have done what can be seen below:   

Amalie:   
-Make basic TCP server that can accept multiple clients    
-Make server collect all usernames in a list and have it choosing a new judge from this list every turn   

Nina:   
-Make basic TCP client that can connect to TCP server   
-Make UI for the client - make it receive and show cards from server + make it possible for player to pick a card   

Adam:   
-Make the client send username of each player to the server   
-Make basic client lobby for presenting the game options for the players   
-Make server collect all answers from players in a list and send it to judge    
-Make server read Q and A files from relative paths instead of absolute paths   
   
Sune:   
-Make decks from text files - lists of strings for Questions and Answers decks   
   
Thomas:       
-Make point system    
-Make function to choose a random question and display it to the players   
-Make function that deals 5 answer cards to each player and delete these cards from the list   
-Make the game wait for enough players before it starts   
    
Eoin:         
-Make it possible for the client to judge received cards   