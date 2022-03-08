# Snake with Teleportation
<img width="366" alt="Screen Shot 2022-03-07 at 11 15 38 PM" src="https://user-images.githubusercontent.com/80590323/157165065-93b96d33-180a-43b3-a983-30a2665183ec.png">
<br>
For our team project we were given the task of creating a game application of the classic game of snake. But with a slight twist, the customer asked us to give it the unique feature of teleportation along with the original features.<br>
<br>
Our teams secondary task for the project was to implement the standard practices that we learned about in our class in regards to the agile software development methodology.  We will go through 3 different iterations over the course of the semester focusing on 3-4 user stories. Each iteration will be focused around 1 user story (at most 2) and will follow the design, development, and deployment cycle. This will allow us to have a deliverable product after each iteration.
<br>
<img width="332" alt="Screen Shot 2022-03-07 at 11 29 49 PM" src="https://user-images.githubusercontent.com/80590323/157166353-fdafde38-d4da-4370-82fd-6aabc78d1243.png">
<br>
We decided that in order to create a snake game that could be played by many different end users that we wanted our game to be a desktop application and that we wanted it to be cross-platform. With this in mind it seemed that Pythons pygame library would be an optimal choice for developing our game.
<br>
<img width="450" alt="Screen Shot 2022-03-07 at 11 34 41 PM" src="https://user-images.githubusercontent.com/80590323/157166818-7c4b2f31-8e71-4968-970f-4d6286c55046.png">
<br>
Along with daily stand up meetings we implemented a trello board to keep track of tasks needed to be completed in order to keep up with our milestone timelines.
<br>
<img width="262" alt="Screen Shot 2022-03-07 at 11 39 16 PM" src="https://user-images.githubusercontent.com/80590323/157167320-5f32cab9-6082-4070-a7f4-5149dc29c29f.png">
<br>
 The added functionality of the trello board also helps to make sure that we were using our time as efficiently as possible by letting each other know when a task was being worked on, just in case it was not mentioned during the stand up meeting.
<br>
<img width="1430" alt="Screen Shot 2022-03-07 at 11 46 33 PM" src="https://user-images.githubusercontent.com/80590323/157168054-131f189b-271d-4b38-b928-d2ff48ac1980.png">
<br>
Iteration 1
<br>
<br>
We then went on to design the software through the use of UML diagrams, more specifically Class, Use Case, Sequence and Deployment diagrams. These are contained within the readme file in the main repo.
<br>
Once design was completed we set out to develop the software. During iteration #1 we decided that our user story was to create a functioning prototype of the snake game, if there was enough time we would try to tackle the teleportation aspect of the game, but given the fact that each team member was not super familiar with the python programming language and the pygame library we would give ourselves the option of pushing teleportation to iteration #2 if we needed to. We first developed the basic mechanics of the game using pygame's drawing functionality for the snake and the food. We used that same functionality to create the grid that the snake would be moving on. From there we decided to put the users current score in the upper left hand corner of the screen.
<br>
<img width="659" alt="Screen Shot 2022-03-08 at 12 21 25 AM" src="https://user-images.githubusercontent.com/80590323/157171505-569fd754-d7c6-4ffe-8b2c-99f3efb996fb.png">

<br>
To create a smooth experience for the user we thought it would be best to design a start screen that would then prompt the user on how to begin a new game. For the time being as during this iteration our user story was to create a functioning prototype we kept it very simple.
<br>


<img width="799" alt="Screen Shot 2022-03-08 at 12 25 18 AM" src="https://user-images.githubusercontent.com/80590323/157171914-c3b9ddc5-f19f-4d0c-b8a7-3caa88b6a675.png">
<br> 
We then went forward with developing a game over screen for when a user steered their snake into its body. Again because this is a prototype that we are creating for this iteration we kept the design very simple. The screen will tell the user that the game is over and display their final score. It will also prompt the user how to start a new game should they decide they wish to play again.
<br>
<img width="797" alt="Screen Shot 2022-03-08 at 12 24 40 AM" src="https://user-images.githubusercontent.com/80590323/157172189-7fb5b1cc-cd18-4f28-805e-436a1afad818.png">
<br>
Then finally we ended on the task of developing a pause screen, because we felt that it is an essential functionality for any successful game to be able to pause and come back to it.
<br>
<img width="796" alt="Screen Shot 2022-03-08 at 12 31 11 AM" src="https://user-images.githubusercontent.com/80590323/157172563-59ebfff7-4deb-486f-abaa-ef428d96be4f.png">
<br>
If you wish to download and play the prototype game at this stage you will have to follow these instructions:<br>
1) You first will need to make sure that python3 is downloaded on your computer, you can go to https://www.python.org and follow the instructions to download for whatever operating system you are using.<br>
2) From there you will need to download the pygame library, this can be achieved by running the following command in your terminal or command line: <br>
pip install pygame <br>
3) Next you will want to setup a new folder on your machine to store the program. Then you can clone the repository from the master branch within this repo and store that clone on your local machine within that folder. <br>
4) From there you can either run the main.py file from an IDE ( I would highly recommend pycharm) or from the command line/ terminal.
