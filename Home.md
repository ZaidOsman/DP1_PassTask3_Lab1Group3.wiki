# Welcome to the DP1_PassTask3_Lab1Group3 wiki!

## The Team

* Zaid Bin Osman (Team Leader)
* Ivan Ong Beng Tiong
* Aynsley Aaron Chong
* Joshua Law Lik Zhiung

The game we decided on is **Battleship**.

[[/images/battleship-hero-logo.png]]

## Overview of the Game

**Battleship**

Battleship is a two player turn based game in which the goal is to destroy the enemy’s fleet before they destroy the player’s fleet. The game is set on a grid board, with each player having access to 6 ships on their fleets. 

Target Platform: PC, Console, Mobiles

Visual Style: Historic, Naval Battles

Audio Style: Battle sounds, with some orchestral background music

## Game screen and flow

[[/images/Capture.jpeg]]

## User Interface

One player each will have two screens with 10 by 10 grid layout, one for positioning your attacks on your opponent’s and the other for positioning your fleet. The grid is positions are labelled, where the columns are labelled with letters from A to J, while the rows are labelled with numbers from 1 to 10.

There will be a counter for each player’s turn. A successful attack is indicated with a red dot while a failed attack is indicated with a white ‘x’ mark. There is also a counter for the remaining ships count for each player and both players can see how many ships are remaining for both sides.

The UI also shows the profile of both players’ profile and statistics, such as their username, which country they came from and how many games they have won and lost.

## Gameplay Screen

[[/images/Gameplay.png]]

This game is a tatical game where you need to guess where the opponent’s battleship is and destroy them. Each player has 5 types of one ship which consist of the Carrier, BattleShip, Destroyer, Submarine and Patrol Boat. Each of the battleship has their own size which will be represented on the grid.

   -	Carrier has a size of 5 box in the grid.

   -	Battleship has a size of box in the grid.

   -	Destroyer has 3, submarine has 2 and patrol boat has 1. The first thing is you need to place your battleship according your mind. And after you are done. Click to confirm to start the game.


•	After both you are your opponent are done, the game will start. You would have to pick one of the any box in the grid of your opponent to see how you miss or hit.

•	If you missed, the white pillar will appear to show you missed, and it will be the opponents turn to pick a box of your grid.

•	If you hit any battleship of your opponent, it will show you a red pillar and you will have another chance to pick a box of your opponent.

•	If you hit a one box battleship, the enemies battleship will appear and shows under bombarding, and you will get another chance to choose another box of the grid.

•	If you hit any battleship of your opponent with a size of 2 box and above, you have a chance to guess where is the next body part of the battleship, if you missed, it will be the enemies turn.

To win This game, you need to find all you opponents battleship and destroy it, or being destroyed by the enemy and lost the game. The “Reveal my Fleet” button is to show you that what place have you placed on you fleet during the game, but it doesn’t shows you your opponents fleet.

### Assets

The following are some assets and dependencies that are required to run the game: 

* Vector images for all the 6 different types of ships 
* Background Image with the grid layout overlay on top for the board
* “Explosion” sounds and “Firing” sounds for the gameplay
* Background Music files
* BattleShip.cs (temp. source filename)
* Score.cs 
* UpdateScreen.cs
* Gameplay.cs



