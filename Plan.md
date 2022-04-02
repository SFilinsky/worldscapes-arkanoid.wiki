# Requirements

## *Step 1:* PVP Arkanoid game room for two players. 

### Problem statement

Arkanoid game room is application which uses Worldscapes Engine and represents single game instance. It does not define how game starts and should be run by matchmaking server later on. 

Game room is started from console and should accept game parameters as arguments. After game is finished room will have to notify external runner about result.

#### Game flow

Two players open an app and gain control of one of two platforms. When (1) both players do first move action , game starts. 

From this point ball moves non-stop. It bounces from left, right walls, platforms. With time it's speed grows so game becomes harder and harder. When ball touches wall behind player platform - player looses 1 point. If both players still have points - return to (1).

Player who's opponent lost all their points wins. Game server has to be restarted now.

#### Notes
1. Player should be able to reconnect any time and play as same platform

#### Game entity model

*Entities:*
- Ball
- Platform
- Walls

*Resources:*
- Time
- Player info
- Game info (start timestamp, duration)

#### Mechanics
- Collisions
- Player points
- Player platform controls
- Ball movement
- Game start on action

### Controls

Platforms are controled by the mouse. Every tick client takes current mouse position, calculates wanted platform position from it and sends update to server. Server in it's turn makes sure that platform is moved in direction of a mouse.

## *Step 2*: Matchmaking

## *Step 3*: Game menu and lobbies

## *Step 4*: Statistics and analytics

## *Step 5*: Additional game modes

## *Step 6*: UI plugins