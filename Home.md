Welcome to the TriviaApp wiki!


The requirements of the system were to create a simple trivia app that would obey the following cases:
1) A user opens the app and presses the quit button to exit gracefully.
2) A user opens the app and presses the start button, they are then brought to the first question page.
3) A user answers the question correctly and is brought to a results page that tells the user they were correct and has a continue button.
4) A user answers the question incorrectly and is brought to a results page that tells the user they were incorrect and has a continue button.
5) A user presses the continue button from the results page and is brought to another question.
6) The user plays a total of 10 questions which are all unique from the other.
7) Once the user has answered all 10 questions, pressing continue no longer brings them back to the question page, it instead brings them to the score page.
8) The user arrives at the score page and sees their score out of 10 and a message either congratulating them or not as well as a continue button which, when pressed will return them to the main menu.

![](https://i.ibb.co/mc0XfMv/Trivia-App-State-Diagram-Umple.png)

figure 1. This is the state diagram representing the system as described in the requirements above. It was generated using the [UmpleOnline](http://cruise.eecs.uottawa.ca/umpleonline/umple.php?model=2007228gpvzw3z) tool.

The main files that are needed to modify the system are the Question file ([triviaQuestions.txt](https://github.com/ielmie/TriviaApp/blob/master/main/assets/triviaQuestions.txt)), the code for the question activity ([Question.java](https://github.com/ielmie/TriviaApp/blob/master/main/java/com/example/triviaapp/Question.java)) and the code for the main activity ([MainActivity.java](https://github.com/ielmie/TriviaApp/blob/master/main/java/com/example/triviaapp/MainActivity.java)).

CHANGING THE TITLE OF THE GAME:


ADDING MORE QUESTIONS:


CREATING YOUR OWN DATABANK OF QUESTIONS:


CHANGING THE NUMBER OF QUESTIONS ASKED BY THE GAME:


FEATURES THAT CAN BE EASILY ADDED:


