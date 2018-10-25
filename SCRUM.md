Work on the server was started after some of the work for the client was done. The overall process took around 10 days - from the 15th of October to the 25th of October. However due to experiencing some problems with github, a new repository was made to handle the code for the server in a more organized way. 

**Sprint 1**
For our first sprint, the goal for the server was to give access to all the clients and see if they can connect to the socket. We made comments that showed us when the clients were connected so we were able to continue working on the communication between server and client.

**Sprint 2**
The second sprint we wanted to see make the server read all the information that the clients were sending. We used the inbuilt Java functions for receiving information - readInt() for integers and readUTF() for Strings.

**Sprint 3**
For the third sprint we had to create all the variations that determine who wins in the game. All options were explored and were organized into a groups of variations that would have the same outcome. That would print out a message with the winner and send it to the client. 

**Sprint 4**
For the forth sprint, we wanted to make the game enable multiple plays. After the end of every game the players are prompted with a message asking if they would want to continue playing. If all of them answer with a "yes" then the game will start all over again, keeping the boolean playAgain equals to true. On the contrary if even one of the players decide they don't want another round of the game, the game gets terminated and the variable playAgain becomes false. 

**Sprint 5**
For the fifth sprint we wanted to optimize the code by using a D.R.Y approach. We decided to create a separate class called Player that would store all the methods (setUsername(), setTool(), etc.) that the players need and keep the mainServer code more organized.

**Sprint 6**
The last sprint was dedicated to making comments explaining what all the different functions do which would make the code more easy to comprehend.