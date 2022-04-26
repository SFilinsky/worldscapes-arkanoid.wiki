# Requirements

## *Step 1:* PVP Arkanoid game room for two players. 

### Problem statement

Arkanoid game room is an application that uses Worldscapes Engine and represents a single game instance. It does not define how the game starts and should be run by a matchmaking server later on. 

The game room is started from the console and should accept game parameters as arguments. After the game is finished room will have to notify the external runner about the result.

#### Game flow

Two players open an app and gain control of one of two platforms. When (1) both players do the first move action, the game starts. 

From this point, the ball moves non-stop. It bounces from left, right walls, and platforms. With time its speed grows so the game becomes harder and harder. When the ball touches the wall behind the player's platform, the player loses 1 point. If both players still have points - return to (1).

The player whose opponent lost all their points wins. The game server has to be restarted now.

#### Notes
1. Player should be able to reconnect any time and play as the same platform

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
- Game start with the action

### Controls

Platforms are controlled by the mouse. Every tick client takes the current mouse position, calculates the wanted platform position from it, and sends updates to the server. The server in its turn makes sure that the platform is moved in direction of a mouse.

## *Step 2*: Matchmaking

## *Step 3*: Game menu and lobbies

## *Step 4*: Statistics and analytics

## *Step 5*: Additional game modes

## *Step 6*: UI plugins