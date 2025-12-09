# Gaming Hub – Console Game Collection in C

Gaming Hub is a terminal-based entertainment program developed in C that bundles together three classic games: Tic Tac Toe, Snaky, and 2048. The application uses ASCII rendering, direct keyboard input via conio.h, and simple animations to create a retro command-line experience.

Upon launch, the program displays a startup sequence, credits, and a menu that allows users to select any of the included games.

**Program Overview**

The application is structured as a single C program with distinct functional sections:

Startup & Menu System – Animated title, rotating credit sequence, and a main menu that routes players to each game module.

Tic Tac Toe Module – Grid rendering, player switching, win detection, and replay prompts.

Snaky Module – Real-time movement, fruit generation, scoring, and collision detection.

2048 Module – Matrix merging logic, random tile spawning, score accumulation, and grid rendering.

## 1. Tic Tac Toe
Description

A classic two-player grid game implemented using a character-mapped array.
Players alternate turns, marking positions from 1 to 9.

**How It Works**

The board is stored as positions '1' through '9'.

**After every move, the program checks:**

three horizontal lines
three vertical lines
two diagonals

**A match produces one of three outcomes:**

Win (when three positions match)
Draw (all squares filled, no match)
Continue (game still in progress)

Screens clear between updates to simulate animation.

**How to Play**

Start the game from the main menu.
The board displays numbered positions.
Player 1 uses X; Player 2 uses O.
On your turn, enter a number (1–9) to claim that cell.
The program updates the board and checks for a win or draw.

When the match ends, you may choose to play again or return to the menu.


## 2. Snaky (Snake Game)
Description

A minimalistic Snake clone using ASCII graphics.
The snake moves continuously, grows when it eats fruit, and the game ends when it hits a wall.

**How It Works** 

The game sets up boundaries using a rectangular ASCII frame.
The snake’s head position is tracked by (x, y).
Fruit spawns at a random coordinate inside the boundary.
Movement speed is controlled using a busy-wait loop.
_kbhit() monitors keystrokes so the program can accept input without blocking.

Collision is detected when:
The snake hits the wall

**Controls**

Arrow Keys – Move Up, Down, Left, Right
Movement occurs continuously; keypresses simply change direction.

**How to Play**

Select Snaky from the menu.
Use arrow keys to guide your snake.
Move to the fruit * to increase your score.
The game ends immediately if you hit the border.

Your final score is displayed before returning to the menu.


## 3. 2048
Description

A complete 2048 tile-merging puzzle implemented using a 4×4 matrix.
Slide tiles in any direction to merge equal values and increase your score.

**How It Works** 

The grid is stored in a 4x4 integer matrix.

Each move:

slides numbers
merges equal adjacent tiles
updates the score
spawns a new tile (2 or 4)

The game ends when:
all cells are full

no valid merges remain

Rendering uses monospaced ASCII formatting with centered values.

**Controls**

Up Arrow – Slide tiles upward
Down Arrow – Slide tiles downward
Left Arrow – Slide tiles left
Right Arrow – Slide tiles right
Esc – Exit game early

**How to Play**

Choose 2048 from the main menu.
Use arrow keys to shift all tiles in one direction.
Combine tiles with the same number to produce higher values.
Keep merging tiles to reach 2048 (or beyond).
If no moves remain, the game ends and the score is shown.

**Future Improvements**

Existing codebase could be expanded with:

High-score saving
Colorized interfaces
Improved snake mechanics (body, tail, self-collision)
Pause menus
Modular separation into multiple source files
Performance improvements (replace busy-wait delay loop)
