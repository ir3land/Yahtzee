# Yahtzee
very simple Yahtzee game 
# Yahtzee - COP3252 Game Project
**Name:** Ireland Bouchard-Pope
**Course:** COP3252 - Java Programming  
**Project:** Assignment X - Game Project  
**Game:** Yahtzee  

## 1. Project Description

This project is a graphical implementation of the dice game Yahtzee. It allows one to four human players to play using a graphical user interface.

Players roll five dice, choose which dice to hold, and select scoring categories to record their points. The game continues until all players have completed their scorecards. At the end, the program determines and announces the winner or winners.

## 2. How to Run the Game

The project is packaged as a runnable Java JAR file named `hwx.jar`.

To run the game, open a terminal in the directory containing the JAR file and enter:

    java -jar hwx.jar

Java SE 27 or a compatible Java runtime is required.

## 3. How to Play

### Starting a Game

1. Launch the program.
2. Select **Start Game** on the welcome screen.
3. Choose the number of players (one through four).
4. Enter a name for each player.
5. Select **Start Yahtzee!** to begin.

### Rolling and Holding Dice

- Each player has five dice.
- Select **Roll Dice** to roll the dice.
- Each player can roll up to three times during a turn.
- Click an individual die to hold it or release it.
- Held dice keep their values during subsequent rolls.
- After rolling, select an available scoring category to finish the turn.

### Scoring

Each player has an individual scorecard. Each scoring category can be selected once per player.

The scoring categories are:

**Upper Section**
- Ones: Sum of all dice showing 1.
- Twos: Sum of all dice showing 2.
- Threes: Sum of all dice showing 3.
- Fours: Sum of all dice showing 4.
- Fives: Sum of all dice showing 5.
- Sixes: Sum of all dice showing 6.
- Upper-section bonus: 35 points when the upper-section subtotal is at least 63.

**Lower Section**
- Three of a Kind: Sum of all dice when at least three dice match.
- Four of a Kind: Sum of all dice when at least four dice match.
- Full House: 25 points for a three-of-a-kind and a pair.
- Small Straight: 30 points for four consecutive numbers.
- Large Straight: 40 points for five consecutive numbers.
- Yahtzee: 50 points for five matching dice.
- Chance: Sum of all five dice.

A category that does not meet its scoring requirements receives zero points.

The game ends when every player has filled all 13 scoring categories. The program announces the player or players with the highest total score.

## 4. Graphical User Interface

The game interface includes:

- A welcome screen and player setup screen.
- A player display showing player names and scores.
- A current-player indicator.
- Five interactive dice buttons for rolling and holding dice.
- A roll counter showing the number of rolls used during the current turn.
- A scorecard containing all 13 scoring categories.
- A winner announcement when the game is complete.

## 5. Object-Oriented Design

The project is organized into separate Java classes:

- **Main.java:** Starts the application and launches the graphical interface.
- **YahtzeeGame.java:** Creates and manages the graphical user interface, screens, buttons, and user interactions.
- **YahtzeeControl.java:** Controls the game flow, player turns, dice rolls, scoring, and game completion.
- **Player.java:** Represents an individual player and stores their name and scorecard.
- **Die.java:** Represents one six-sided die and handles rolling.
- **DiceSet.java:** Manages the five dice and their held or released states.
- **ScoreCard.java:** Stores each player's scores, calculates the upper-section subtotal and bonus, and tracks completed categories.
- **ScoreCategory.java:** Defines the 13 available scoring categories using an enumeration.

The project uses object-oriented design to separate the graphical interface, game control, dice, players, and scoring functionality.

## 6. Additional Features

- Supports player setup for one to four human players.
- Allows players to hold and release individual dice between rolls.
- Displays player scores and updates category availability based on the current player's scorecard.
- Automatically determines and announces the winner or tied winners.

## 7. Project Files

The JAR archive includes:
- All Java source files (`.java`).
- All compiled Java class files (`.class`).
- This README file.
- The manifest required to launch the application.

