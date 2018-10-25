Work on the server was started after some of the work for the client was done. The overall process took place from the 15th of October to the 25th of October. However due to experiencing some problems with github, a new repository was made to handle the code for the server in a more organized way. From the start of the project we decided to use system out prints to check the code all the time and where the code might have failed and where there might have been bugs. We had some problems with usernames working so instead of having player1_username, player2_username and so on, we replaced this with a class called Player that were implemented later on.

**Sprint 1**
For our first sprint, the goal for the server code was to give access to all the clients and see if they can connect to a socket. We made system out prints that showed us when the clients were connected to a socket so we were able to continue working on the communication between server and client.

**Sprint 2**
The second sprint we wanted to make the server read all the information that the clients were sending and writing it back to the client. This included the usernames of the players and the tools they picked (tools meaning their throws like rock, paper, and scissors). We used the inbuilt Java functions for reading and writing information - readInt() for integers and readUTF() for Strings, these are for reading the clients info, and writeInt() and writeUTF() for sending the information back to the client.

**Sprint 3**
For the third sprint, we had to implement all the outcomes that determine who wins the game. We calculated all the different outcomes and organized them into if statements in the form of hardcode. We were more troubled with getting the client and server to communicate and therefore decided on hardcoding to hasten the process a bit. The hardcode would check the different tools and compare them to determine the winner and then write the outcome to the client.

**Sprint 4**
For the fourth sprint, we wanted to make the play again function so the players are able to play more games in a row. After the end of every game, the players are prompted with a message asking if they would like to continue playing. If all of them answer with a "y" then the game will start all over again, keeping the boolean playAgain equals to true. On the contrary, if just one of the players decide they don't want another round of the game and replies with "n", the game gets terminated and the variable playAgain becomes false. 

**Sprint 5**
For the fifth sprint we wanted to optimize the code by using a D.R.Y approach. We decided to create a separate class called Player that would store all the methods (setUsername(), setTool(), etc.) that the players need and keep the mainServer code more organized.

**Sprint 6**
The last sprint was dedicated to making comments explaining what all the different functions do which would make the code more easy to comprehend. 